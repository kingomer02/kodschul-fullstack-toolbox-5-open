# Lab 19.3 - Lösung: Vertiefende Übung: Aktionen aus der Oberfläche auslösen

## Aufgabe 1-2: `TicketCard` und `NewTicketForm`

Siehe vollständigen Code im Theorieteil (Lab 19.3, Abschnitte "Status-Button auf `TicketCard`" und "Neues Ticket anlegen").

## Aufgabe 3-4: `App.tsx` mit `loadTickets`

```tsx
// frontend/src/components/Column.tsx
import { TicketCard } from "./TicketCard";

interface Ticket {
  id: string;
  title: string;
  assignee: string;
}

interface ColumnProps {
  title: string;
  tickets: Ticket[];
  token: string;
  onChanged: () => void;
}

export function Column({ title, tickets, token, onChanged }: ColumnProps) {
  return (
    <div className="column">
      <h2>{title}</h2>
      {tickets.map((ticket) => (
        <TicketCard
          key={ticket.id}
          id={ticket.id}
          title={ticket.title}
          assignee={ticket.assignee}
          token={token}
          onChanged={onChanged}
        />
      ))}
    </div>
  );
}
```

`Column` braucht `token` und `onChanged` selbst nicht, reicht sie aber an jede `TicketCard` weiter.

```tsx
// frontend/src/App.tsx
import { useEffect, useState } from "react";
import { LoginForm } from "./components/LoginForm";
import { Column } from "./components/Column";
import { NewTicketForm } from "./components/NewTicketForm";

interface Ticket {
  id: string;
  title: string;
  assignee: string;
  status: "To Do" | "In Progress" | "Done";
}

function App() {
  const [token, setToken] = useState<string | null>(null);
  const [tickets, setTickets] = useState<Ticket[]>([]);

  function loadTickets(currentToken: string) {
    fetch("http://localhost:3000/tickets", {
      headers: { Authorization: `Bearer ${currentToken}` },
    })
      .then((res) => res.json())
      .then(setTickets);
  }

  useEffect(() => {
    if (token) loadTickets(token);
  }, [token]);

  if (!token) {
    return <LoginForm onLoggedIn={setToken} />;
  }

  return (
    <div className="container-fluid">
      <NewTicketForm token={token} onCreated={() => loadTickets(token)} />
      <div className="row">
        <div className="col-12 col-md-4 column todo">
          <Column
            title="To Do"
            tickets={tickets.filter((t) => t.status === "To Do")}
            token={token}
            onChanged={() => loadTickets(token)}
          />
        </div>
        <div className="col-12 col-md-4 column in-progress">
          <Column
            title="In Progress"
            tickets={tickets.filter((t) => t.status === "In Progress")}
            token={token}
            onChanged={() => loadTickets(token)}
          />
        </div>
        <div className="col-12 col-md-4 column done">
          <Column
            title="Done"
            tickets={tickets.filter((t) => t.status === "Done")}
            token={token}
            onChanged={() => loadTickets(token)}
          />
        </div>
      </div>
    </div>
  );
}

export default App;
```

## Aufgabe 5-6: Testen

Neues Ticket per Formular anlegen → erscheint sofort in "To Do". Klick auf "Weiter →" → Ticket wechselt sichtbar in "In Progress".

## Aufgabe 7: Commit

```bash
git add -A
git commit -m "feat: wire create/move-status actions in the React frontend"
```

## Grenzen

Jede Aktion lädt die komplette Ticketliste neu, statt nur das betroffene Ticket lokal zu aktualisieren - für die Kursgröße ausreichend performant, bei sehr vielen Tickets wäre eine gezieltere State-Aktualisierung sinnvoller.
