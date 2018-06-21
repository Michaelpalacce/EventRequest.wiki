The server is exported from the main module:

> const { Server } = require( 'event_request' )

The server constructor accepts the following options:

**protocol** - String - The protocol to be used ( http || https ) -> Defaults to http

**httpsOptions** - Object - Options that will be given to the https webserver -> Defaults to {}

**port** - Number - The port to run the webserver/s on -> Defaults to 3000

**clusters** - Number - The amount of instances of the webserver to be started. Cannot be more than the machine's CPUs -> Defaults to the max amount of CPUs of the machine's

**communicationManager**- CommunicationManager - The communication manager to be used for the IPC communication between the master and the workers -> Defaults to base CommunicationManager

**errorHandler** - ErrorHandler - The error handler to be called when an error occurs inside of the EventRequest -> Defaults to base errorHandler

# The server is started by calling server.start();

***
The server has 2 ways of adding routes/middleware

When adding a Route the **server.add(route)** can be used

route accepts 3 parameters:
* handler - Function - The callback function ! Required
* route - String|RegExp - The route to match - optional if omitted the handler will be called on every request
* method - String|Array - The method(s) to be matched for the route - optional if omitted the handler will be called on every request as long as the route matches


***

Middlewares can be added by **server.use('middlewareName', middlewareOptions)**

Available middleware:
* logger -> Sets up the logger
* * Accepted options:
* * - logger - Logger - which must be provided in order for the logger to be added and must be an instance of Logger

* setFileStream

* templatingEngine -> Sets the templating engine
* * Accepted options:
* * - engine - TemplatingEngine - the templating engine to be used. Must be an instance of TemplatingEngine defaults to BaseTemplatingEngine
* * - options - Object - the options to be passed to the engine

* session -> Adds one or many SecurityManager descendants 
* * Accepted options:
* * - sessionName - String - the session name ( aka cookie name ) - Defaults to sid
* * - authenticationRoute - String - The route on which authentication should happen ! Required
* * - tokenExpiration - Number - The Time to keep the tokens before they expire - Defaults to 0 which is forever
* * - authenticationCallback - Function - The callback to be called when authentication has to happen. This callback must return a boolean - Defaults to ()=>{ return false; };
* * - managers - Array - The managers to be added to the security ( they have 2 parameters : instance which must be an instance of SecurityManager and options which are options to be passed to that specific manager only - Defaults to { instance : AuthenticationManager }, { instance : SessionAuthenticationManager }, { instance : LoginManager }, { instance : SessionSaveManager } if default is passed to the array

* bodyParser -> Adds one or many BodyParser descendants 
* * Accepted options:
* * - parsers - Array - Array of BodyParser descendants. If the array has a key default these parsers will be added:  { instance : FormBodyParser }, { instance : MultipartFormParser }, { instance : JsonBodyParser }

* parseCookies -> Parses cookies and saves them to event.cookies

* addStaticPath -> adds static resource path
* * Accepted options:
* * - path - String - The path to make available 

* timeout -> Adds a timeout to the request
* * Accepted options:
* * - timeout - Number - the time after which the request should timeout