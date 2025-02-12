The Flownami Wiki is the place to come if you're looking for information on setting up the project, learning about the technology we've chosen, or want to catch up on what we've done in previous sessions.

# Documentation

One of the main goals behind building Flownami is to enable you to learn more about the technology that the web is built on. That means we'll be focusing on using **HTML** and **JavaScript**, over **HTTP**.

You'll need to get friendly with the docs. Mozilla's Developer Network (MDN) is fantastic, hosting some of the best tutorials, guides, and reference docs for both these fundamental technologies:

- [HTML on MDN][HTML]
- [JavaScript on MDN][JavaScript]

Note that we'll be writing our JavaScript as [TypeScript] when it's easy to do so, largely due to TypeScript's current popularity.

MDN also have a great [Learn web development][learn] page, and a large collection of docs on other [web technologies] (such as [HTTP], [browser events], [performance], etc).

While we typically focus more on the code-related aspects of software development at Software Crafters, we'll also encounter some [CSS] as we build Flownami's user interface. You won't need to learn CSS as well if you're not interested, but there's an opportunity to dive in if you'd like to.

To shine a light on just how much can be done with modern HTML and JavaScript, we're steering clear of "frameworks" (e.g. React, Vue, Angular, Svelte, etc). We've selected tech that provides a very thin wrapper around the features provided by HTTP servers and web browsers.

Here's the documentation for the projects we're using:

- [Deno](https://docs.deno.com/) — a JavaScript and TypeScript runtime that we're using to write our application server
- [Express](https://expressjs.com/) — a lightweight library for building server-rendered web pages
- [EJS](https://ejs.co/) — a JavaScript templating engine that we use (with Express) to produce the HTML that makes up Flownami's user interface

[HTML]: https://developer.mozilla.org/en-US/docs/Web/HTML
[JavaScript]: https://developer.mozilla.org/en-US/docs/Web/JavaScript
[TypeScript]: https://www.typescriptlang.org/docs/

[learn]: https://developer.mozilla.org/en-US/docs/Learn_web_development
[web technologies]: https://developer.mozilla.org/en-US/docs/Web
[HTTP]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview
[browser events]: https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Scripting/Events
[performance]: https://developer.mozilla.org/en-US/docs/Web/Performance

[CSS]: https://developer.mozilla.org/en-US/docs/Web/CSS
