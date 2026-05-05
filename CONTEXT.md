# Cost Splitter

A tool for tracking shared expenses during group travel. Users record who paid for what, how the cost is split, and what each person owes at the end of a trip.

## Language

**Trip**:
A named group travel event that a set of Participants belong to (e.g., "Family Vacation 2026"). The top-level container for all Expenses and Settlements.
_Avoid_: Group, Event, Room

**User**:
A person with an account who can join one or more Trips.
_Avoid_: Member, Person

**Participant**:
A User in the context of a specific Trip. Expenses are split among Participants. A User becomes a Participant by joining a Trip.
_Avoid_: Member, Attendee

**Expense**:
A cost incurred during a Trip. Carries an amount, description, date, Payer, a set of Participants it covers, and a Split method.
_Avoid_: Cost, Bill, Transaction, Charge

**Payer**:
The Participant who paid for an Expense out of pocket.
_Avoid_: Owner, Creator

**Split**:
The method used to divide an Expense's amount among its Participants. One of: Equal (each Participant pays the same share), Fixed Amount (each Participant pays a specified dollar amount), or Percentage (each Participant pays a specified percentage).
_Avoid_: Division, Allocation, Share method

**Balance**:
The net amount a Participant owes or is owed across all Expenses in a Trip. A positive Balance means others owe them money; a negative Balance means they owe others.
_Avoid_: Debt, Amount due, Running total

**Settlement**:
A recorded payment from one Participant to another within a Trip, reducing the outstanding Balance between them.
_Avoid_: Payment, Transfer, Reimbursement

**Settled**:
The state of a Participant's Balance in a Trip being zero — all Expenses have been accounted for and sufficient Settlements have been recorded.
_Avoid_: Paid, Cleared, Done

## Relationships

- A **Trip** has one or more **Participants**
- A **User** can be a **Participant** in many **Trips**
- An **Expense** belongs to exactly one **Trip**
- An **Expense** has exactly one **Payer** (who must be a **Participant** in that Trip)
- An **Expense** is shared among one or more **Participants** (a subset of the Trip's Participants)
- A **Settlement** belongs to exactly one **Trip** and involves exactly two **Participants**

## Example dialogue

> **Dev:** "When a **Participant** adds an **Expense**, do all **Participants** in the **Trip** get added automatically?"
> **Domain expert:** "No — the person adding the **Expense** selects which **Participants** are part of it. Not everyone on the **Trip** has to share every **Expense**."

> **Dev:** "What's the difference between a **Balance** and a **Settlement**?"
> **Domain expert:** "A **Balance** is calculated — it's the net result of all **Expenses**. A **Settlement** is a real-world payment that someone records to say 'I paid this person back.' Once enough **Settlements** cover the **Balance**, the **Participant** is **Settled**."

## Flagged ambiguities

- "Participants" was used at both the Trip level (who's in the trip) and the Expense level (who shares this expense) — resolved: **Participant** is a Trip-level concept; the subset on an Expense is "the Participants on this Expense" (no separate term needed).
