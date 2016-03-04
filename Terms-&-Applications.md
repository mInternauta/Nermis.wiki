## Nermis Terms & Applications

# Service (Nermis Services)
Services are the destination that Nermis will monitor. Each service has its properties, such as name, description, URL, Watcher, and extended properties usually store usual information usual for Watchers.

Fixed services properties are:

| Name        | Description                                                                                        |
|-------------|----------------------------------------------------------------------------------------------------|
| Name        | The service name, cant contain spaces or special characters.                                       |
| Description | The description                                                                                    |
| RepeatEvery | Repeat Every x seconds, If the RepeatEvery is 0 or lesser the watcher will only run in the startup |
| RefUrl      | Service Ref Url                                                                                    |
| Watcher     | Watcher Name, use _service -watchers_ to see avaliable watchers.                                     |

# Watcher (Nermis Watchers)
Watchers are the agents that monitor a service, they implement a communication protocol.
Each Watcher has its individual properties that must be configured by the service for proper functioning.

To see all a watchers properties: service -watcherprops [Watcher Name]

To see all avaliable watchers: service -watchers
