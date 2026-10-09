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
