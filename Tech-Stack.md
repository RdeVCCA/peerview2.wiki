The teck stack currently used is
- Frontend
  - Nunjucks (templating engine)
  - CSS (styles)
  - JavaScript (scripts)
- Backend
  - TypeScript (lanugage)
  - Express (framework)
  - Node.js 18 (JavaScript runtime)
  - MySQL (database)

# Why...
## Nunjucks
Nunjucks was chosen because it promised to have a syntax similar to Jinja. Jinja is already taught in the computing curriculum. I did say that "taught in the Computing curriculum" is not a top consideration, but taking a look at other templating engines out there, they are either too ugly (EJS), too different (Pug) or are just ever so slightly different from Jinja that it would be easy to confuse both of them (Handlebars).

However, because Jinja was made for Python and Nunjucks was made for JS, there are parts where their syntax is different, but they are still very similar.

Plus, the Nunjucks docs literally state how to use it with Express.

## Express
Express was chosen because it was widely adopted. I was hoping to use Node.js' large ecosystem to make some coding tasks easier (especially authentication) and Express is very commonly used so I chose it.

## TypeScript
In cPanel you are only offered 4 options for your backend:
- PHP
- Node.js (JavaScript)
- Ruby
- Python

PHP code can get really ugly really fast, but that's not the main reason why I don't want to use it. The real reason is that PHP doesn't come with tools to help me deal with obscure bugs like "Warning: Cannot modify header information - headers already sent" that just don't happen on backend frameworks.

Python has problems (see below), Ruby has pretty much the same problems as Python, JavaScript as well but at least I can guarantee RdeV members have some experience with it, plus JS tooling and Node.js standard library isn't too bad.

But there's one more thing, and that's TypeScript, which compiles down to JS. This means we can actually use TS in cPanel.

A type system is, I'd say, critical for backend, because it lets you catch bugs and errors that you would never even think about testing. That's why I chose TS (on top of the massive JS ecosystem).

## MySQL
cPanel uses that; I don't have a choice and I don't see a need to use any other thing.

# Why not...
## Frontend framework
Well if you don't count Nunjucks as a frontend framework, it's because I don't think PeerView will be complex enough to justify the need for
a frontend framework.

On top of that, most popular frontend frameworks introduce a metric ton of tooling (I distinctively recall SvelteKit having Vite integrations). It's usually not very clear what 80% of stuff a frontend framework comes with does, and for PeerView only the remaining 20% is really needed.

Compare this with Nunjucks. It's basically a JS package that converts template files (`.njk`) to valid HTML for your server to hand over to the browser. I'm not saying it's simple, but it's way more intuitive and doesn't come with all that garbage, plus I can actually guarantee that the HTML output is not only human readable, but also has changed only in the places I told it to, when I have to debug the HTML output.

## SCSS
~Sass or SCSS are languages that compile to CSS. I'm trying to redesign PeerView so that it isn't too difficult to implement (unlike the original, huh I wonder who designed it), thus there really is no need for these. At most it helps save maybe 2-3 lines of CSS per file? I don't really want to deal with compiling even more files on top of TS.~

EDIT: currently considering Less. I realized that having mixins would save a bit of repetitive code, but for now I haven't looked into how to integrate Less with Express yet.

## Tailwind
...just write CSS?

## Python
I don't trust the code I write in Python because there is no way to guarantee that I passed in the correct values and didn't forget to handle
a `None` somewhere. This is especially true when dealing with fetching data from a database.

Backend programming isn't very forgiving, if you make a mistake somewhere and push to production the next day you will wake up with a dozen emails and messages saying that PeerView is down because the server crashed.

Python (Flask specifically) was a very compelling reason to use Python because it is taught in Computing lessons. But then I realized that this choice doesn't matter for people who don't take Computing; what matters more is that future maintainers can understand what the Express code does.

Plus TS web dev experience probably looks a lot better than Python web dev experience on a resume.