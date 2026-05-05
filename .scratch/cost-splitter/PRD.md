Status: needs-triage

# Cost Splitter — PRD

## Problem Statement

When travelling in groups, people pay for shared expenses at different times and in different amounts. Keeping track of who paid for what, who owes whom, and how to settle up at the end of a trip is error-prone and stressful when done manually — spreadsheets go out of date, Venmo requests get forgotten, and disagreements arise over how costs should be split.

## Solution

A web application that lets groups of friends and family track shared expenses during a trip. Users create a Trip, invite others to join as Participants, and record Expenses as they happen — specifying who paid and how the cost is split. The app calculates each Participant's running Balance and suggests the minimum number of Settlements needed to square up at the end of the trip. Participants can record Settlements and mark themselves as Settled.

## User Stories

### Account management

1. As a new user, I want to sign up with my name and email, so that I can access the app and join Trips.
2. As a returning user, I want to log in with my email and password, so that I can access my account and Trips.
3. As a logged-in user, I want to view my account details, so that I can verify my name and email are correct.
4. As a logged-in user, I want to update my display name, so that other Participants see the right name on Expenses and Settlements.

### Trip management

5. As a User, I want to create a Trip with a name, so that I have a place to track expenses for a group travel event.
6. As a Trip creator, I want to invite other Users to join my Trip by email, so that they can record and view Expenses.
7. As a User, I want to join a Trip I've been invited to, so that I become a Participant and appear on Expenses.
8. As a Participant, I want to view all Trips I belong to, so that I can switch between different group travel events.
9. As a Participant, I want to see the list of other Participants in a Trip, so that I know who is sharing expenses with me.
10. As a Participant, I want to see a Trip's summary at a glance — total spent, my Balance, and whether I am Settled — so that I understand my current standing without reading every Expense.

### Expense recording

11. As a Participant, I want to add an Expense to a Trip, so that others know I paid for something on our behalf.
12. As a Participant adding an Expense, I want to enter the amount, description, and date, so that the Expense has enough context for others to understand.
13. As a Participant adding an Expense, I want to select the Payer from the list of Participants, so that the correct person gets credit for paying.
14. As a Participant adding an Expense, I want to select which Participants share the Expense, so that only the relevant people are charged.
15. As a Participant adding an Expense, I want to choose a Split method (Equal, Fixed Amount, or Percentage), so that the cost is divided the way the group agreed.
16. As a Participant adding an Expense with an Equal Split, I want the app to automatically divide the amount evenly, so that I don't have to calculate shares manually.
17. As a Participant adding an Expense with a Fixed Amount Split, I want to enter a specific dollar amount for each Participant, so that uneven contributions are captured exactly.
18. As a Participant adding an Expense with a Percentage Split, I want to enter a percentage for each Participant, so that proportional splits (e.g., adults vs. children) are handled correctly.
19. As a Participant, I want the app to validate that a Percentage Split adds up to 100%, so that I catch data entry mistakes before saving.
20. As a Participant, I want the app to validate that a Fixed Amount Split adds up to the total Expense amount, so that no cost is unaccounted for.
21. As a Participant, I want to edit an Expense I recorded, so that I can correct mistakes in the amount, description, or Split.
22. As a Participant, I want to delete an Expense I recorded, so that accidental or duplicate entries can be removed.
23. As a Participant, I want to view all Expenses in a Trip in chronological order, so that I can follow the spending history.
24. As a Participant, I want to view the details of a single Expense — including who paid, who it was split among, and each person's share — so that I understand exactly what I owe for that item.

### Balances

25. As a Participant, I want to see my current Balance in a Trip, so that I know the net amount I owe or am owed.
26. As a Participant, I want to see the Balance of every other Participant in a Trip, so that I can understand the full financial picture of the group.
27. As a Participant, I want the Balance to update automatically whenever an Expense or Settlement is added or edited, so that the figures are always current.
28. As a Participant, I want to see a breakdown of which Expenses contributed to my Balance, so that I can verify the calculation.

### Settlements

29. As a Participant, I want to see the app's suggested minimum set of Settlements to bring everyone to Settled, so that the group can square up with as few transactions as possible.
30. As a Participant, I want to record a Settlement — specifying who paid, who received, and the amount — so that the repayment is tracked in the app.
31. As a Participant, I want to see the full history of Settlements in a Trip, so that I can verify that payments were made and by whom.
32. As a Participant, I want to see my Settlement status — whether I am Settled or how much I still owe/am owed — so that I know if any action is needed on my part.
33. As a Participant, I want to see each other Participant's Settlement status, so that I can follow up with people who haven't settled yet.

## Implementation Decisions

### Modules

**User / Auth module**
Handles sign-up, login, and account management. Exposes: `createUser`, `loginUser`, `getUser`, `updateUser`. Thin layer over the auth and database infrastructure.

**Trip module**
Handles Trip creation, Participant invitations, joining, and Trip queries. Exposes: `createTrip`, `inviteParticipant`, `joinTrip`, `getTrip`, `getTripsForUser`, `getParticipants`.

**Expense module**
Handles adding, editing, deleting, and querying Expenses within a Trip. Coordinates with the Split Calculator to compute shares before persisting. Validates that the Payer and all selected Participants are members of the Trip. Exposes: `addExpense`, `editExpense`, `deleteExpense`, `getExpenses`, `getExpense`.

**Split Calculator** *(deep module — pure function)*
Accepts an amount, a list of Participant IDs, and a Split method, and returns each Participant's share. Has no I/O. Validates invariants (percentages sum to 100%, fixed amounts sum to total). This is the core financial logic of the product.

**Balance Calculator** *(deep module — pure function)*
Accepts all Expenses and recorded Settlements for a Trip and returns the net Balance for each Participant. Has no I/O. Determines Settled status by checking whether a Participant's Balance is zero.

**Settlement Suggester** *(deep module — pure function)*
Accepts a map of Participant Balances and returns the minimum number of directed Settlements (from → to → amount) that would bring every Participant to Settled. Uses a debt-minimization algorithm (greedy matching of highest creditor against highest debtor). Has no I/O.

**Settlement module**
Handles recording, querying, and deleting Settlements within a Trip. Exposes: `recordSettlement`, `getSettlements`, `deleteSettlement`. Delegates Balance recalculation to the Balance Calculator.

### Data model (high level)

- `User` — id, name, email, password hash
- `Trip` — id, name, created by (User id), created at
- `Participant` — id, trip id, user id (join table between Trip and User)
- `Expense` — id, trip id, amount (integer cents), description, date, payer (Participant id), split method, created at
- `ExpenseParticipant` — expense id, participant id, share (integer cents)
- `Settlement` — id, trip id, from participant id, to participant id, amount (integer cents), recorded at

Amounts stored as integer cents to avoid floating-point rounding errors.

### Key constraints

- A Payer must be a Participant in the Trip.
- Expense Participants must all be Participants in the Trip.
- A Settlement's two Participants must both be in the Trip.
- Percentages on a Percentage Split must sum to exactly 100.
- Fixed Amounts on a Fixed Amount Split must sum to the Expense amount.

## Testing Decisions

A good test verifies observable external behavior — what comes out given what goes in — not how the module achieves it internally. Tests should not assert on private state, intermediate steps, or implementation choices that could change.

All seven modules will have tests:

**Split Calculator** — unit tests covering all three Split methods, rounding edge cases (e.g., amounts that don't divide evenly), and validation errors (percentages not summing to 100, fixed amounts not summing to total). These are pure function tests with no setup overhead.

**Balance Calculator** — unit tests covering: single Expense, multiple Expenses with different Payers, partial Settlements reducing Balances, full Settlements reaching Settled status, and Trips where some Participants have zero Balance from the start.

**Settlement Suggester** — unit tests covering: all Participants already Settled (no suggestions), two Participants with a simple one-way debt, three or more Participants where naive pairwise settlement would require more transactions than the minimum, and verification that suggested Settlements bring all Balances to zero.

**Expense module** — integration tests covering: adding an Expense persists shares correctly, editing recalculates shares, deleting removes the Expense and its shares, and validation errors are rejected.

**Trip module** — integration tests covering: creating a Trip, inviting and joining as a Participant, and that a User appears only once per Trip.

**Settlement module** — integration tests covering: recording a Settlement persists correctly, querying Settlement history returns entries in order, and deleting a Settlement removes it.

**User / Auth module** — integration tests covering: sign-up creates a User, duplicate email is rejected, login returns the correct User, and invalid credentials are rejected.

## Out of Scope

- **Multi-currency support** — all Expenses are recorded in USD. See `docs/adr/0001-usd-only.md`.
- **Push notifications or email reminders** for unpaid Balances.
- **Receipt photo uploads** attached to Expenses.
- **In-app payments** — the app tracks Settlements but does not facilitate money movement.
- **Trip archiving or deletion**.
- **Recurring expenses**.
- **Expense categories or tags**.

## Further Notes

- The Settlement Suggester is a standalone pure function with no dependencies — it can be prototyped and tested completely independently of the rest of the system, and is a good first thing to build.
- The Balance Calculator depends on the Split Calculator's output (stored shares), not on recalculating Splits on the fly — this means shares must be snapshotted at Expense creation time and not recomputed dynamically.
- Storing amounts as integer cents (not floats) is the right default from the start; retrofitting this later is painful.
