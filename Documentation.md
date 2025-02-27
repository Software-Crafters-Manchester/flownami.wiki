> [!TIP]
> We **strongly recommend** that you don't use any AI tools while working on Flownami. The point of this project is to help you learn about the technology that web apps (and frameworks like React) are built with. You can't learn that by copying/pasting AI-generated code. **There are no shortcuts to becoming an effective developer — you have to invest time in reading the documentation.**

Even on its best day, AI coding tools are no better than the most popular snippets of code that it can find online. This is literally the definition of "average". Is being as good as the next person with an AI coding assistant going to get you hired? If you're lucky. Take luck out of the equation by learning stuff yourself. The good news is, most people are leaning on AI tools, and they're not learning as much as you can, if you read the docs…

## The Web "Platform"

One of the main goals behind building Flownami is to enable you to learn more about the technology that the web is built on. That means we'll be focusing on using **HTML** and **JavaScript**, over **HTTP**.

You'll need to get friendly with the docs. Mozilla's Developer Network (MDN) is fantastic, hosting some of the best tutorials, guides, and reference docs for both these fundamental technologies:

- [HTML on MDN][HTML]
- [JavaScript on MDN][JavaScript]

Note that we'll be writing our JavaScript as [TypeScript] when it's easy to do so, largely due to TypeScript's current popularity.

MDN also have a great [Learn web development][learn] page, and a large collection of docs on other [web technologies] (such as [HTTP], [browser events], [performance], etc).

While we typically focus more on the code-related aspects of software development at Software Crafters, we'll also encounter some [CSS] as we build Flownami's user interface. You won't need to learn CSS as well if you're not interested, but there's an opportunity to dive in if you'd like to.

[HTML]: https://developer.mozilla.org/en-US/docs/Web/HTML
[JavaScript]: https://developer.mozilla.org/en-US/docs/Web/JavaScript
[TypeScript]: https://www.typescriptlang.org/docs/

[learn]: https://developer.mozilla.org/en-US/docs/Learn_web_development
[web technologies]: https://developer.mozilla.org/en-US/docs/Web
[HTTP]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview
[browser events]: https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Scripting/Events
[performance]: https://developer.mozilla.org/en-US/docs/Web/Performance

[CSS]: https://developer.mozilla.org/en-US/docs/Web/CSS

## Docs for the Server

To shine a light on just how much can be done with modern HTML and JavaScript, we're steering clear of "frameworks" (e.g. React, Vue, Angular, Svelte, etc). We've selected tech that provides a very thin wrapper around the features provided by HTTP servers and web browsers.

Here's the documentation for the projects we're using:

- Deno (see <https://docs.deno.com/>) is the JavaScript (and TypeScript) runtime that we're using to write our server. The docs are excellent. In particular:
  - [Fundamentals] provides a good overview of how Deno works, and is well worth your time
  - The [Examples] are very useful, illustrating things like how to test your code, deploy your site, etc
  - The [Reference docs] are very thorough (it's a good idea to familiarise yourself with what kind of things are covered in here, once you've kicked the tyres a bit)
- [Express] — a lightweight library for building server-rendered web pages
- [EJS] — a JavaScript templating engine that we use (with Express) to produce the HTML that makes up Flownami's user interface

Note that all the software in this section runs on the server, not in the browser. We'll be writing most of the code that runs in the browser ourselves!

[Fundamentals]: https://docs.deno.com/runtime/fundamentals/
[Examples]: https://docs.deno.com/examples/
[Reference docs]: https://docs.deno.com/runtime/reference/

[Express]: https://expressjs.com/
[EJS]: https://ejs.co/