## Server
- The server shall authenticate users using MakerRepo user accounts.
- The server shall allow at least 8 clients to be connected at once.
- The server shall respond to API queries in 200 ms or lower on average.
- The server shall communicate with MakerRepo to verify in which space a user is currently signed into (if any).
- The server shall deny requests to start a print if the current user is not signed into the Makerspace (via MakerRepo).

## Client
- The client shall support a minimum of 4 connected printers at once while delivering at least 99.9% of G-code commands on time.
- The client shall keep printers running even if network connectivity is lost.
- The client shall send connected printers' state to the server at least every 5 seconds.
- The client shall send statistics of running prints to the server at least every 2 seconds.
- The client shall retry connecting to the server if network connectivity is lost at least once every 30 seconds.

## Website
- The website shall initially load within 2 seconds.
- Navigating from one page to the next shall take less than 1 second.
- The website shall have a quick start wizard to help new users learn how to use the website.
- The website shall display printers' current state (connected, idle, printing).
- The website shall display statistics when a printer is printing (elapsed time, estimated time remaining, temperature).
- The website shall allow users to cancel their own prints.
- The website shall allow staff to cancel any ongoing print.
- The website shall have a text box to enter a cancellation reason when a staff member cancels another user's print.