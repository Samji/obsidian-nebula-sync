webserver->database connector->{runtime layer}Language Specification(Frameworks/Librarys):
Apache->{PHP-FPM}PHP(Laravel, Symphony, Joomla, Wordpress)
Apache->Gunicorn->{CPython}Python(Django, Flask, FastAPI)
Apache->Go
Apache->Puma->{Ruby Interpreter(MRI/YARV)}Ruby(Rails, Sinatra)
Java(Spring Boot)
C#(ASP.NET)
Kotlin
Rust(Axum, Actix Web)
Elixir(Phoenix)
Perl
Apache->Prisma/Sequelize/Mongoose->{Node.js}Javascript(Express,js, Nest.js, Fastify, Koa.js, Hapi.js, Adonis.js)

Apache forwards http requests to the app server (Puma, Gunicorn, a Node process) or to PHP-FPM, which runs the code

- **Language** = the grammar and meaning (Ruby, Python, JavaScript)
- **Implementation/runtime** = the program that executes it (MRI, CPython, Node)
- **Framework** = a library you build with (Rails, Django, Express)
- **App server** = a library that handles HTTP and calls your app (Puma, Gunicorn; Node has this built in)
- **Web server/proxy** = Apache or Nginx in front, forwarding requests

Node on the server answering requests - the backend, replacing
Node only running at build time - its tooling and the backend is something else

Starting Puma:
rails server - that command runs a small Ruby script who's first line points to at the Ruby executable, MRI, and gives it that script to read
MRI parses the script and compiles it to bytecode
YARV the virtual machine inside MRI executes the bytecode
the script says require 'puma' MRI finds pumas .rb files on disk and parses/compiles them
YARV executes the bytecode
Pumas Ruby code opens a listening port (127.0.0.1:3000) (remember YARV is executing this)
Pumas code results in YARV reading config.ru which loads Rails and my code

One request comes in:
Browsers asks apache for /articles/42  - Apache opens a connection to the 127.0.0.1:3000 socket
Pumas accept loop running on YARV takes the connection and hands it to a free thread
the thread reads the raw text and parses it
YARV builds an env hash describing the request
it calls app.call(env) and executes all the rails and my code
the code results in a Rack triple being returned (status code, headers and a body)
the Puma library is used by YARV to turn that back into http text and writes it to the socket
Apache receives the response and passes it onto the browser

----
Starting the Node/Express App:
run node index.js - the OS starts the node executable
Node executable - a C++ program with V8(the JS Engine) and libuv (the library that handles sockets, files and the event loop) built in.

There is no seperate app server step like Puma

V8 parses index.js, compiles it to bytecode, and starts executing it, the same idea as MRI and YARV

require('express') loads Express from disk by Node's module loader finding node_modules/express, reads its files, compiles and runs them, then does the same for its dependencies

const app = express() creates the app object
app.listen(3000) opens the port. 
Express calls Node's built in http.createServer(app) and then .listen(3000)

my script reaches its last line but the process doesnt exit - libuv still has an open handle (the listening socket), so Node keeps running its event loop, sitting idle and blocked in the kernal until something happens.

In Node the loop is part of the runtime itself.

One request comes in:
1. Apache connects to 127.0.0.1:3000 and writes the http text
2. the kernel signals libuv, the event loop wakes up, accepts the connection and reads the bytes
3. Node's built-in HTTP parser extracts the method, path and headers
4. Node builds req and res objects and calls app(req, res) - thats Javascript running on V8, on one main thread
5. Express runs its stack in order: Morgan, route matching, the the handler