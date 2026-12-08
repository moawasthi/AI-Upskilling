Refresh my slide deck "Kanban Delivery Status" with current data from Jira.

## Rules
- Jira is READ-ONLY: never edit, re-date, assign, transition or comment on any issue.
- Site: mohitawasthi04.atlassian.net, project AMGT.
- Exclude status = Cancelled from every count, table and percentage.
- "Today" = the date this runs (Asia/Calcutta). Overdue = due date before today AND not Done.
- If a number can't be verified in Jira, write "Not verified" instead of estimating.
- Keep the deck's existing layout, styling and slide order.

## Swimlanes (Jira component → swimlane), in this order
1. Office Tasks  → component = Mohit-Office
2. Personal      → component = Mohit-Personal AND component not in (Mohit-Office)
3. Study         → component = Mohit-Study
4. Music         → component = Mohit-Music AND Aarohi-Music 
5. Teach → component = Aarohi-Study
An issue tagged both Office and Personal counts under Office only.

## Queries
- Status counts and open items (full board):
  project = AMGT AND status != Cancelled AND <swimlane filter>
- Last-15-days progress:
  project = AMGT AND status != Cancelled AND <swimlane filter> AND created >= -15d
- Overdue:
  project = AMGT AND status != Cancelled AND statusCategory != Done
  AND duedate < startOfDay() AND <swimlane filter>

## Steps
1. Per swimlane: count issues in Backlog, To Do, In Progress and Done.
   Done % = Done ÷ total (excluding Cancelled), rounded to a whole number.
2. Per swimlane: list open (not Done) issues with key, summary, status and due date;
   flag overdue ones.
3. Executive summary slide: one headline, one row per swimlane
   (Total | Done | In Progress | Overdue), and one recommended next step.
   An overdue item appearing in more than one swimlane is mentioned once.
4. One slide per swimlane, in the order above: headline, four tiles
   (Total | Done % | In Progress | Overdue), status counts, open-items table.
5. Finish with one line stating what changed since the last version.
![Uploading image.png…]()
