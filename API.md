## Why it was written
We needed a server to accept commands from the extension so that the
extension could be used as a client to add, view and update tracers and tracer
events. This is that server. It also serves a small web interface GUI to control
the current state of the tracers and view the results it has collected.

## Routes
This is server is a REST API. It accepts the following HTTP requests to modify the
state of the application:

~~~
* POST    - /tracers:                   Add a tracer
* GET     - /tracers/generate:          Generate a tracer
* GET     - /tracers/{tracerID}/request:Get a tracer's request
* GET     - /tracers/{tracerID}:        Get a tracer
* GET     - /tracers:                   Get all tracers
* POST    - /tracers/events/bulk:       Add a large number of tracer events to multiple tracers
* GET     - /tracers/{tracerID}/events: Get all corresponding events for a tracer
* POST    - /tracers/{tracerID}/events: Add an event
* POST    - /labels:                    Add a label
* GET     - /labels/{tracerID}:         Get a label
* GET     - /labels:                    Get all labels
* GET     - /:                          Base of web application
~~~