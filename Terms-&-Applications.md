## Nermis Terms & Applications

### Service (Nermis Services)
Services are the destination that Nermis will monitor. Each service has its properties, such as name, description, URL, Watcher, and extended properties usually store usual information usual for Watchers.

Fixed services properties are:

| Name        | Description                                                                                        |
|-------------|----------------------------------------------------------------------------------------------------|
| Name        | The service name, cant contain spaces or special characters.                                       |
| Description | The description                                                                                    |
| RepeatEvery | Repeat Every x seconds, If the RepeatEvery is 0 or lesser the watcher will only run in the startup |
| RefUrl      | Service Ref Url                                                                                    |
| Watcher     | Watcher Name, use _service -watchers_ to see avaliable watchers.                                     |

### Watcher (Nermis Watchers)
Watchers are the agents that monitor a service, they implement a communication protocol.
Each Watcher has its individual properties that must be configured by the service for proper functioning.

To see all a watchers properties: service -watcherprops [Watcher Name]

To see all avaliable watchers: service -watchers

## Applications

### Nermis Service and CLI
The Nermis can work in service mode or CLI (Command Line Interface), to start the Nermis in service mode just pass the argument: --service

### Nermis Web Server
The Nermis has a built-in webserver, listening on port 5000 by default. _To change this port see the command "settings"_

| Path       | Description                             |
|------------|-----------------------------------------|
| /charts.do | Displays all generated charts.          |
| /status.do | It shows the state of current services. |

The web server also supports the custom page in LUA, see the example in LUAwebscripts. You can also customize the default pages in Data\Templates and in Data\Web

### Nermis DeepInspector
Simple TCP server that runs on port 5050, responds to any information. It can be used with the Deep Watcher