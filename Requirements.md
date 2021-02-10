# Server
- The server shall authenticate users using MakerRepo user accounts.

# Client
- The client shall support a minimum of 4 connected printers at once while delivering at least 99.9% of G-code commands on time.
- The client shall keep printers running even if network connectivity is lost.
- The client shall send connected printers' state to the server at least every 5 seconds.
- The client shall send statistics of running prints to the server at least every 2 seconds.

# Website
- The website shall initially load within 2 seconds.
- Navigating from one page to the next shall take less than 1 second.
- The website shall have a quick start wizard to help new users learn how to use the website.
- The website shall display printers' current state (connected, idle, printing).
- The website shall display statistics when a printer is printing (elapsed time, estimated time remaining, temperature).