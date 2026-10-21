# Setup
```
mkdir myapp
cd myapp
npm init
```

accept the defaults except for index.js - type app.js express just prefers it
```
npm install express
```

to use the generator instead of manually:
```
npx express-generator --view=pug pugsy
```

choose a view if other than the default

```
npm install
$ DEBUG=myapp:* npm start
```

# Blurb
Express is a routing/middleware layer, not a framework, no ORM, no database. express-generator only scaffolds the app shell (folder structure, one view engine wired up, a couple of stub route files) — it has no idea what "users" means and can't generate CRUD for a concept it doesn't have.
# Template libraries
- Pug
- EJS
- Hogan