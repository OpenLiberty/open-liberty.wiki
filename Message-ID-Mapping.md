The following table is a mapping of common message IDs of interest in traditional WebSphere Application Server to message IDs in WebSphere Liberty. This table is not a complete mapping of all message IDs.

|  T-WAS Code  |  T-WAS Message  |  Liberty Code  |  Liberty Message  |  Comments  |
|----|-----|----|---|---|
| SECJ0129E | Authorization failed for user {0} while invoking {1} on {2}, {3} | CWWKS9104A | Authorization failed for user {0} while invoking {1} on {2}. The user is not granted access to any of the required roles: {3}. | |
| WSVR0001I | open for e-business | CWWKF0011I | The server defaultServer is ready to run a smarter planet. | Because Liberty employs lazy loading, some services and applications may not be fully initialized |
