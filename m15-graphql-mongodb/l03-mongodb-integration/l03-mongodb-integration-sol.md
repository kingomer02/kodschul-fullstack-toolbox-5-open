# Lab 15.3 - Lösung: MongoDB-Integration für TeamBoard

## Aufgabe 1: Installation

```bash
cd backend
npm install mongodb @apollo/server @as-integrations/express4 graphql graphql-tag
```

## Aufgabe 2: `TicketRepository` mit MongoDB

Siehe vollständigen Code im Theorieteil (Lab 15.3, Abschnitt "MongoDB-Treiber einbinden").

## Aufgabe 3: Service und Routen anpassen

`TicketService` mit `async`/`await` und `update` sowie die vollständige `index.ts` mit `start()` stehen im Theorieteil. Die wichtigsten Stellen:

```ts
// backend/src/index.ts (Ausschnitt)
app.get("/tickets", async (req, res) => {
  res.status(200).json(await repository.getAll());
});

app.patch("/tickets/:id/status", async (req, res) => {
  const ticket = await service.moveToNextStatus(req.params.id);
  if (!ticket) return res.status(404).json({ error: "ticket not found" });
  res.status(200).json(ticket);
});
```

Erwartete Logs nach `docker compose up -d --build`:

```text
Connected to MongoDB
Seeded sample tickets
TeamBoard backend listening on port 3000 (REST + /graphql)
```

## Aufgabe 4-5: GraphQL-Schema und Einhängen

Siehe vollständigen Code im Theorieteil (Abschnitte "GraphQL-Schema für Tickets" und `index.ts`). Eingehängt wird mit:

```ts
await apolloServer.start();
app.use("/graphql", expressMiddleware(apolloServer));
```

## Aufgabe 6: Testen im Playground

```graphql
query {
  tickets {
    id
    title
    status
  }
}

mutation {
  createTicket(title: "GraphQL-Ticket") {
    id
    status
  }
}
```

## Aufgabe 7: Persistenz prüfen

```bash
docker compose restart backend
# erneute tickets-Query zeigt weiterhin alle Tickets, inkl. des per GraphQL angelegten
# im Log fehlt jetzt "Seeded sample tickets" - die Collection ist nicht mehr leer
```

## Aufgabe 8: Commit

```bash
git add -A
git commit -m "feat: connect backend to MongoDB and add GraphQL API"
```

## Grenzen

Es gibt noch keinen Zugriffsschutz - jede Person mit Netzwerkzugriff auf den Container kann Tickets lesen und anlegen. Das behebt Modul 16 mit JWT-Authentifizierung.
