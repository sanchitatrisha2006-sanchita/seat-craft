# SeatCraft: exam seating planner (Stage 3 prototype)

SeatCraft helps an exam cell create seating plans. This is a basic working version with sample data.

## Try the full journey
1. **Students:** check the 115 sample students.
2. **Rooms:** click benches in Rooms 101 to 103 to mark them broken, pillar or accessible.
3. **Plan:** click "Generate plan", view the penalty breakdown, and click two benches to swap them.
4. Export the plan as CSV or print the room shown.
5. **Lookup:** enter a roll number to find its room, row and bench.

## What works
- Automatic seating: accessible seats first, then random placement improved by repeated swaps
- Penalty score with a rule-wise breakdown; red outline marks a subject or roll number problem
- Manual swap, room editing, roll number lookup, CSV export, printing

## What is still left
- Uploading a real student list (CSV) and adding or removing rooms
- Late students and late bench changes without regenerating the whole plan
- Saving the plan (it is lost when the page is closed or refreshed)
- Editing rule weights, and testing with real classroom data

## How to run
Open `index.html` in a browser. No installation is needed.

Built with HTML, CSS and JavaScript.
