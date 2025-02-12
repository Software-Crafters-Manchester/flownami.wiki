After [[last week's meetup|20250116 Project Kickoff]], where we decided to write Flownami in TypeScript (and Paul suggested that we should use [Deno](https://deno.com) instead of Node.js), @gma and @alasdairsmith had a play with Deno.

It's great, and comes with great support for TypeScript without faffing with setting up the developer tools that make TypeScript development easier (e.g. tsc, ts-node, tsx, prettier, or eslint). Deno comes with all that stuff out of the box.

So we're trying Deno. If we run into a problem, we can always switch back to Node.js. And in the meantime, we'll get to try something new.

## Group code-along session

We had a look at Deno, covering:

- [[Installing Deno]]
- Creating the new project with `deno init`
- Quick overview of the Deno commands
  - `deno install` to download any necessary JavaScript packages
  - `deno test --watch`
  - `deno fmt` and `deno lint`
  - `deno task`
- Deno's [compatibility with Node and NPM] packages

[compatibility with Node and NPM]: https://docs.deno.com/runtime/fundamentals/node/

Then we installed and used a couple of libraries that'll make it easy for us to dynamically generate and serve HTML on a Deno server.

We:

- installed [Express.js] to handle incoming HTTP requests
- created a small app that would serve text on Flownami's home page
- installed the [EJS] templating engine, to make it easy to generate HTML

[Express.js]: https://expressjs.com
[EJS]: https://ejs.co

## Next time

Now that we've got the basic technology for building our site installed, we think we're nearly ready to start writing code.

Next week we'll think about exactly what we'll build. What's going to be in our "first release"?