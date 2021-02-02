# Outline
3DCloud is a system that will allow 3D printers to communicate with a central server for print setup and management. It will use SAML for authentication to allow integration within an existing login system and allow granular control over user rights so anyone can log in and start a print with ease.

Project tasks and issues will be managed through [ZenHub](https://www.zenhub.com/), which is built on top of GitHub Issues. CI/CD will be done with GitHub actions.

# Objectives
- Remove the need to transfer files with SD cards, which break fast and are lost easily
- Reduce wear and tear on machines by reducing the usage of the printer's user interface
- Gather useful statistics on printer usage, runtime, failure rate, and more
- Allow users to keep track of print progress
- Notify users when a print fails and why
- Support for possible further hardware add-ons (e.g. LED to indicate printer status, filament runout detection, etc.)

# Criteria for Success
- System is deployed and being used by Makerspace staff
- New users are able to start a print through the website within a few minutes of first interacting with it.
- Print quality is not affected by network activity.
- Website displays live information about all printers (temperature, print status, uptime, any potential errors, etc.).
- A single Raspberry Pi shall support up to 4 printers simultaneously.
- Website takes less than 2 seconds to display on initial load.

# Team Members
- Nicolas Gnyra ([nicoco007](https://github.com/nicoco007))

# Expected Architecture
Since the Makerspace's website [MakerRepo](https://makerepo.com) uses Ruby on Rails, this project will also use it to allow for easier maintenance in the future. It will therefore have a monolithic backend, which is ideal for the Makerspace's situation since we are not expecting the hundreds of thousands of concurrent users that would warrant the use of a more scalable/cloud-based stack. Since the server will eventually be storing files, it may be necessary to have an external storage solution in the cloud; this is already done by MakerRepo through AWS S3 so this project will follow that.

The frontend will be built with Angular 11. This will allow maximum decoupling between the backend and frontend. Angular is preferred over React or Vue because it enforces good programming standards rather than just suggesting them.

This system will also rely on printers being able to connect to the Internet. The University of Ottawa's Makerspace currently owns mostly Ultimaker 2+ printers, which cannot connect to the Internet on their own. To solve this issue, we will be using Rapsberry Pis (or similar [single-board computers](https://en.wikipedia.org/wiki/Single-board_computer)) that will be connected to the printers via USB. These printers will run a client program to allow bidirectional communication between the central server and the printers. This client program most likely be written in a language like C# (compiled to bytecode) rather than Ruby (interpreted) to avoid performance bottlenecks (due to the relatively low power of single-board computers) while staying developer-friendly. I may also explore platforms such as [Balena](https://www.balena.io/) to make deployment and updates to these client devices easier.

# Anticipated Risks
The only anticipated risk related to this endeavour is that it may be difficult to convince people that this is better than using SD cards, which may seem easier and simpler to do. However, with an increasing number of laptops no longer having SD card slots and the ongoing costs of constantly having to replace SD cards and USB adapters for those cards, I believe this project is still worth the effort. To make things easier for the end user, we could also explore:
- Creating a plugin for [Cura](https://ultimaker.com/software/ultimaker-cura), the intermediary software that converts 3D models into something the printer understands.
- Integrating Cura's backend directly into the server, allowing users to simply upload the 3D model and convert it remotely with predefined profiles known to work well with the printers. This is expected to be a lot work and is a low-priority stretch goal.

# Legal and Social Issues
No legal or social issues are anticipated for the development and release of this product.

# Initial Plans for Release
For the initial releases, the server component of this project will be deployed on the same machine that hosts MakerRepo. The client will initially be deployed to a single Raspberry Pi and connected to a maximum of 4 printers for testing purposes.