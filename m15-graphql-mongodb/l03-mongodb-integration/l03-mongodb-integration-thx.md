# Modul 15: GraphQL und MongoDB

## Lab 15.3 - MongoDB-Integration für TeamBoard

---

## Lab-Ziel

Du bindest den offiziellen MongoDB-Treiber ins Backend ein, ersetzt die In-Memory-Speicherung durch eine echte MongoDB-Collection und ergänzt ein GraphQL-Schema für Tickets neben der bestehenden REST-API.

**Leitfragen:**

<details>
<summary>Warum ändert sich auch `TicketService`, obwohl nur die Speicherung auf MongoDB umgestellt wird?</summary>

`TicketRepository` kapselt die Datenhaltung, die Methodennamen (`add`, `findById`, `getAll`) bleiben gleich. Neu ist aber, dass jeder Datenbankzugriff Zeit braucht und deshalb ein Promise zurückgibt. Wer `findById` aufruft, muss jetzt `await` davorschreiben - das zieht sich vom Repository über den Service bis in die Routen. Außerdem ändert der Service ein Ticket nicht mehr nur im Arbeitsspeicher: Die Änderung muss per `update` zurück in die Datenbank.

</details>

<details>
<summary>Warum laufen REST und GraphQL im selben Backend-Prozess nebeneinander, statt getrennte Server zu sein?</summary>

`@apollo/server` mit `@as-integrations/express4` lässt sich als zusätzliche Middleware in eine bestehende Express-App einhängen - beide APIs teilen sich denselben Prozess, Port und Datenzugriff über `TicketRepository`.

</details>

---

## MongoDB-Treiber einbinden

```bash
cd backend
npm install mongodb @apollo/server @as-integrations/express4 graphql graphql-tag
```

```ts
// backend/src/repositories/ticket-repository.ts
import { Collection, MongoClient } from "mongodb";
import { Ticket } from "../models/ticket";

export class TicketRepository {
  private collection: Collection<Ticket> | undefined;

  async connect(mongoUrl: string): Promise<void> {
    const client = new MongoClient(mongoUrl);
    await client.connect();
    this.collection = client.db().collection<Ticket>("tickets");
    console.log("Connected to MongoDB");
  }

  async add(ticket: Ticket): Promise<void> {
    // Kopie speichern: insertOne hängt sonst ein _id-Feld an das Objekt
    await this.collection!.insertOne({ ...ticket });
  }

  async findById(id: string): Promise<Ticket | null> {
    return this.collection!.findOne({ id }, { projection: { _id: 0 } });
  }

  async getAll(): Promise<Ticket[]> {
    return this.collection!.find({}, { projection: { _id: 0 } }).toArray();
  }

  async update(ticket: Ticket): Promise<void> {
    await this.collection!.updateOne({ id: ticket.id }, { $set: { ...ticket } });
  }

  async count(): Promise<number> {
    return this.collection!.countDocuments();
  }
}
```

- Alle Methoden werden `async`, weil Datenbankzugriffe nie synchron ablaufen - die Express-Routen aus Modul 14 brauchen dafür `await` vor jedem Aufruf.
- `projection: { _id: 0 }` blendet die interne MongoDB-ID aus, damit die Antworten genauso aussehen wie in Modul 14.
- `update` schreibt ein geändertes Ticket zurück, `count` zeigt, ob die Collection noch leer ist.

## `TicketService` wird ebenfalls `async`

```ts
// backend/src/services/ticket-service.ts
import { Ticket } from "../models/ticket";
import { TicketRepository } from "../repositories/ticket-repository";

export class TicketService {
  constructor(private repository: TicketRepository) {}

  async moveToNextStatus(id: string): Promise<Ticket | undefined> {
    const ticket = await this.repository.findById(id);
    if (!ticket) return undefined;

    const order: Ticket["status"][] = ["To Do", "In Progress", "Done"];
    const nextIndex = Math.min(
      order.indexOf(ticket.status) + 1,
      order.length - 1
    );
    ticket.status = order[nextIndex];
    await this.repository.update(ticket);
    return ticket;
  }

  async assign(id: string, assignee: string): Promise<Ticket | undefined> {
    const ticket = await this.repository.findById(id);
    if (!ticket) return undefined;
    ticket.assignee = assignee;
    await this.repository.update(ticket);
    return ticket;
  }
}
```

Ohne `await this.repository.update(ticket)` meldet `PATCH /tickets/:id/status` zwar den neuen Status, in der Datenbank bliebe aber der alte stehen.

---

## GraphQL-Schema für Tickets

```ts
// backend/src/graphql/schema.ts
import gql from "graphql-tag";
import { TicketRepository } from "../repositories/ticket-repository";

export const typeDefs = gql`
  type Ticket {
    id: ID!
    title: String!
    description: String
    assignee: String
    status: String!
  }

  type Query {
    tickets: [Ticket!]!
  }

  type Mutation {
    createTicket(title: String!, description: String, assignee: String): Ticket!
  }
`;

export const createResolvers = (repository: TicketRepository) => ({
  Query: {
    tickets: () => repository.getAll(),
  },
  Mutation: {
    createTicket: async (
      _: unknown,
      args: { title: string; description?: string; assignee?: string }
    ) => {
      const ticket = {
        id: `t-${Date.now()}`,
        title: args.title,
        description: args.description ?? "",
        assignee: args.assignee ?? "",
        status: "To Do" as const,
      };
      await repository.add(ticket);
      return ticket;
    },
  },
});
```

Die Routen aus Modul 14 bekommen `async` und `await`. Neu ist die Funktion `start()`: Sie verbindet zuerst die Datenbank, legt beim allerersten Start die Beispieltickets an, hängt GraphQL unter `/graphql` ein und startet erst dann den Server. Das bisherige `app.listen` am Dateiende und das `sampleTickets.forEach(...)` oben fallen weg - beides passiert jetzt in `start()`.

```ts
// backend/src/index.ts
import express from "express";
import { ApolloServer } from "@apollo/server";
import { expressMiddleware } from "@as-integrations/express4";
import { TicketRepository } from "./repositories/ticket-repository";
import { TicketService } from "./services/ticket-service";
import { sampleTickets } from "./data/sample-tickets";
import { typeDefs, createResolvers } from "./graphql/schema";

const repository = new TicketRepository();
const service = new TicketService(repository);

const app = express();
app.use(express.json());

app.get("/tickets", async (req, res) => {
  res.status(200).json(await repository.getAll());
});

app.get("/tickets/:id", async (req, res) => {
  const ticket = await repository.findById(req.params.id);
  if (!ticket) return res.status(404).json({ error: "ticket not found" });
  res.status(200).json(ticket);
});

app.post("/tickets", async (req, res) => {
  const { title, description, assignee } = req.body;
  if (!title) return res.status(400).json({ error: "title is required" });
  const ticket = {
    id: `t-${Date.now()}`,
    title,
    description: description ?? "",
    assignee: assignee ?? "",
    status: "To Do" as const,
  };
  await repository.add(ticket);
  res.status(201).json(ticket);
});

app.patch("/tickets/:id/assign", async (req, res) => {
  const { assignee } = req.body;
  if (!assignee) return res.status(400).json({ error: "assignee is required" });
  const ticket = await service.assign(req.params.id, assignee);
  if (!ticket) return res.status(404).json({ error: "ticket not found" });
  res.status(200).json(ticket);
});

app.patch("/tickets/:id/status", async (req, res) => {
  const ticket = await service.moveToNextStatus(req.params.id);
  if (!ticket) return res.status(404).json({ error: "ticket not found" });
  res.status(200).json(ticket);
});

const port = process.env.PORT ?? 3000;

async function start() {
  await repository.connect(
    process.env.MONGO_URL ?? "mongodb://mongo:27017/teamboard"
  );

  // Beispieltickets nur beim allerersten Start anlegen
  if ((await repository.count()) === 0) {
    for (const ticket of sampleTickets) {
      await repository.add(ticket);
    }
    console.log("Seeded sample tickets");
  }

  const apolloServer = new ApolloServer({
    typeDefs,
    resolvers: createResolvers(repository),
  });
  await apolloServer.start();
  app.use("/graphql", expressMiddleware(apolloServer));

  app.listen(port, () =>
    console.log(`TeamBoard backend listening on port ${port} (REST + /graphql)`)
  );
}

start().catch((err) => {
  console.error("Startup failed:", err);
  process.exit(1);
});
```

---

## Checkpoint

Der GraphQL-Playground unter `http://localhost:3000/graphql` liefert per `tickets`-Query dieselben Daten wie `GET /tickets`; ein Container-Neustart (`docker compose restart backend`) zeigt weiterhin alle zuvor angelegten Tickets, weil sie jetzt in MongoDB statt im Arbeitsspeicher liegen.

## Projektbezug

Damit überleben Tickets erstmals einen Server-Neustart. Modul 16 sichert die API mit JWT-Authentifizierung ab.
