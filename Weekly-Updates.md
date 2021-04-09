## Winter 2021
### Week of 2021-01-18
- Wrote the project overview.
- Started laying out plans for major milestones and goals.
- Met with the client; said goals and miletones made sense and had a few suggestions related to possible hardware addons (most likely out of scope, but might investigate if there's some time left at the end).
- Set up biweekly meetings with client on Friday starting next week.

### Week of 2021-01-25
- Worked on planning and wrote some basic requirements/goals. More details will be added as the project is being worked on.
- Will be meeting with client next week instead of this week since nothing in particular needs to be discussed as of yet.

### Week of 2021-02-01
- Started some experimentation with client/server communication via WebSocket
  - Turns out WebSockets on their own are rather low-level and Rails communicates via WebSocket with an additional layer on top, so I have a little bit more work to do than expected
  - Communication is JSON based, so file transfers for prints will most likely end up being a REST endpoint
- Experimented a bit with serial communication to 3D printers
  - Turns out the "protocol" used to upload files to the printer's SD card is *very* slow, so that isn't a viable option &ndash; will have to stream G-code in real time instead

### Week of 2021-02-08
- Worked on architecture and requirements
- Continued work on ActionCableSharp

### Week of 2021-02-15
- Continued work on ActionCableSharp

### Week of 2021-02-22
- Finished up ActionCableSharp
- Added tests for ActionCableSharp

### Week of 2021-03-01
- Started working on serial communication with printer

### Week of 2021-03-08
- Implemented checksum validation to commands sent over serial
  - I noticed some problems when the USB cable connecting the client and the printer is too long or just unreliable, this should help mitigate those
- Verified serial communication with printer is fast enough to actually print stuff

### Week of 2021-03-15
- Found out there's a special G-code command (M401) [implemented in Ultimaker's fork of Marlin](https://github.com/Ultimaker/Ultimaker2Marlin/blob/master/Marlin/Marlin_main.cpp#L138) that *seems* to abort the print immediately &ndash; will have to double-check with an actual machine. This doesn't affect (current) development, but is something to keep in mind.

### Week of 2021-03-22
- Went to the Makerspace to verify compatibility with the Ultimaker 2+ machines
  - M401 cancels queued movements but doesn't stop heating or other blocking operations; will need some other "abort immediately" system (simply disconnecting the printer and reconnecting immediately seems to work)
  - Baudrate of 250,000 doesn't work with SerialPort/SerialPortStream out-of-the-box! Made some changes to SerialPortStream [available in this repo](https://github.com/3DCloud/SerialPortStream) so it works.

### Week of 2021-03-29
- Started work on a prototype
  - Mostly client/server work
  - Set up base database schema

### Week of 2021-03-05
- Started work on the website
  - Client/printer management
  - Basic printer control panel with commands and current state (temperatures)

## Summer 2021
*Updates will only be inserted when significant*

## Fall 2021