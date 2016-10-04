# Remote Drawing

We have a new feature after several months of downtime. I realized I was going to need some tools to create masks for an opera I'm working on and the ability to "live draw" on the set might prove pretty useful for masking. As such I've added the "Live Draw" and "Remote Drawing" features.

Live Drawing allows another motion instance to send mouse events to another motion instance. This is a simple client-server relationship. The server enables remote drawing by hitting _**F2**_. This disables the mouse controls on the server and allows a client to send OSC commands to control the mouse. The client can enable OSC broadcast by pressing _**F3**_ which will display a terrible Swing dialog. Here you can enter the IP address of the server and the port (44321). 

If the connection exists it will start sending mouse events over OSC to the server which can then process the events. Remote key events will be sent from the client and will be mirrored on the server. The only exception to these keys are the _**F-Keys**_ which are exempt from broadcast as they control specific system commands.