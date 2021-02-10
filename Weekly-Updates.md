## Week of 2021-01-18
- Wrote the project overview.
- Started laying out plans for major milestones and goals.
- Met with the client; said goals and miletones made sense and had a few suggestions related to possible hardware addons (most likely out of scope, but might investigate if there's some time left at the end).
- Set up biweekly meetings with client on Friday starting next week.

## Week of 2021-01-25
- Worked on planning and wrote some basic requirements/goals. More details will be added as the project is being worked on.
- Will be meeting with client next week instead of this week since nothing in particular needs to be discussed as of yet.

## Week of 2021-02-01
- Started some experimentation with client/server communication via WebSocket
  - Turns out WebSockets on their own are rather low-level and Rails communicates via WebSocket with an additional layer on top, so I have a little bit more work to do than expected
  - Communication is JSON based, so file transfers for prints will most likely end up being a REST endpoint
- Experimented a bit with serial communication to 3D printers
  - Turns out the "protocol" used to upload files to the printer's SD card is *very* slow, so that isn't a viable option &ndash; will have to stream G-code in real time instead

## Week of 2021-02-08
- Worked on architecture and requirements