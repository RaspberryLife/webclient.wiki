# Welcome to the RaspberryLife Webclient wiki!

## JS Files Overview

### Websocketclient
Enables connection to RaspberryLife Server via web socket.
The web socket client authenticates the client to the server and establishes a connection for further communication. 

### Protofactory
Dynamically builds ProtoBuf messages using different parameters.

### Message handler
Handles incoming ProtoBuf messages by the server

### Logic
An Interface allowing drag/drop input to build and transmit Logic messages to the server.

### Logicparser
Parses all modules in the corresponding Initiator and Retriever fields and builds arrays out of them.

### Debug
Debug console that allows building and sending completely custom ProtoBuf messages.

### Settingspage
Saves user data locally into cookies and sends them to the server. On page restore, old user data is retrieved again.