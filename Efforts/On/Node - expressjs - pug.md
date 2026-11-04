[[nodejs]]
[[expressjs]]

##### Default express installation directory:
![[Pasted image 20261019150337.png]]

##### package.json:
![[Pasted image 20261019150443.png]]

##### default bin/www:
Part 1:
![[Pasted image 20261019154714.png]]

Part 2:
![[Pasted image 20261019154751.png]]

##### default app.js:
![[Pasted image 20261019150538.png]]

#### npm start
![[Pasted image 20261020103454.png]]

npm start invokes the npm program
npm reads package.json and looks specifically at scripts.start finding "node ./bin/www"
npm prints "starter-express-pug@0.0.0 start" "> node ./bin/www" purely as a transcript of what it found and is about to execute
npm spawns a child Node process with that command "node ./bin/www" that runs indefinately until the server is killed

#### node ./bin/www
functions are defined - **normalizePort() {} onError() {} onListening() {}** 
the three require() calls run synchronously:
- **require('../app')** - executes app.js - every app.use() call runs, the fully configured configured Express app object is returned and stored in the app variable
- **require('debug')** - loads the debug module
- **require('http')** - loads Node's builtin HTTP module giving access to createServer
**normalizePort()** runs - if a port is dezfined that gets returned - if not, 3000 is returned
app.set('port', port) runs - this stores the port value as a named setting on the Express app object
**http.createServer(app)** - creates http.Server object with app wired in as its request-handling callback - at this point the server exists in memory but is not listening to anything
**server.listen(port)** is called - this kicks off the asynchronous process of asking the os to bind a socket to that port - listen() does not block waiting for the bind to finish
**server.on('error', onError)** and **server.on('listening', onListening)** attach the two functions **onError** and **onListening** as callbacks to be invoked by Node whenever the server object emits those respective events - nothing gets run - its just registrations
OS finishes or fails the bind:
- the server emits 'error' which invokes **onError(error)** - that function inspects error.code, logs a message and calls process.exit(1)
- the server emits 'listening' which invokes **onListening()** - that function calls server.address() and logs which port its listening on via debug()

At this point nothing in the script is actively running - the event loop is parked waiting for incoming TCP connections on that socket

When a request arrives Node invokes **app** (the function handed to createServer) with req/res - thats when app.js starts processing a request

#### a request comes in
![[Pasted image 20261020103454.png]]

Node's core parser reads the raw bytes off the socket, parses the request line and headers and constructs the req (IncomingMessage) and res (ServerResponse) objects

Node invokes the callback handed to http.createServer() - in this case 'app' - app(req, res) gets called for every single request
##### routes/index.js
![[Pasted image 20261020140608.png]]

Express's app function is really a dispatcher over an internal array of everything that was registered with app.use() in the order they were added in app.js.
Each entry either calls:
- next() - meaning I'm done pass it to the next one in line
- ends the response itself - stop here nothing after me runs for this request

for the three example initial requests the walk starts the same way:
**app.use(logger('dev'))**
- logger('dev') **(Morgan)** - registers a hook that will log the request/response summary once the response finishes then immediately calls next() to let the request keep moving
	- this accounts for the status code
	- this accounts for the timing
	- its logged on completion, not entry, even though the hook attaches at the start of the chain
**app.use(express.json())**
- checks the Content-Type header - these are get requests with no body - nothing to parse
- calls next()
**app.use(express.urlencoded({ extended: false }))**
- no form body - nothing to parse
- calls next()
**app.use(cookieParser())**
- parses any Cookie header into req.cookies
- calls next()

##### GET /
**app.use(express.static(path.join(dirname, 'public')))**
- checks the public folder for a file that matches the url path / 
- there is no public/index.html
- calls next()

**app.use('/', indexRouter)**
- var indexRouter = require('./routes/index')
- indexRouter is invoked as a function passing it the req and res objects that have been flowing through the whole chain since Node's HTTP parser first created them plus a next function that if called resumes the outer apps stack
**res.render('index', { title: 'Express' })**
- renders the pug view
- ends the response