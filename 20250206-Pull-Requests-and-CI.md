Two weeks ago (see [[20250123 Creating the Deno Project]]) we created a new Deno project, and set ourselves up with a working test.

We didn't quite have time to setup Continuous Integration (i.e. running our tests automatically on GitHub), so we decided to set that up today.

But we started with a chat about "pull requests", why we think they'll be a good way for members of the group to work together, and showed people how to get started (by "forking" the project). 

## Pull requests

We want everyone in the group to be able to work on the project on their own computers (we only really learn things by doing it yourself, so this is really important), and then contribute their work back to the project.

There are two ways we could do this:

1. Give everyone write access to the main Flownami Git repository, and all push all our changes to that repository
2. [[Fork the Project]] to our own GitHub accounts (to which we'll automatically have write access), and contribute our changes by [[Making Pull Requests]] to the main project

We're going to try option 2. It's initially a bit more work for attendees, but will save a lot of time at the start of each session setting people up to contribute. Also, knowing how to fork a project and contribute changes is a useful thing to be able to do, and can be great for your learning and career growth (it's the first step on starting to contribute to open source).

We talked about how to fork, and drew a sketch to illustrate what was going on. Since then we've written up the steps required on the [[Fork the Project]] page, so if you're not used to forking and missed the session or want a recap, have a look at that.

## How we're running our tests

Our first test was very simple. It retrieved the home page from our running web server, and checked that "Flownami" could be found in the HTML.

It's pretty basic, but it helped us get going with Deno's testing framework. It also lets us know whether the app will load and can serve pages.

However, because it loads a real web page, we need our app to be running (on a known TCP port), in order for the test to succeed. This is easy to arrange on our local computers; we can start the server in one terminal with:

```sh
deno task dev
```

…then open another terminal window and run the tests with:

```sh
deno test -A
```

To configure GitHub, we need to be able to do both of those things in a single command.

The Deno team have provided us with [configuration to run tests] on GitHub Actions (nice!), so we copied that. See the `.github/workflows` folder in the repository.

Graham came up with a single command that started the server, ran the tests, and then stopped the server, and while he (I) thought it worked, it later turned out to be buggy.

GitHub determine whether your tests pass or fail by checking the [exit code] of your test command. If you're interested in the details, the Deno docs talk about how "Deno tasks" (defined in `deno.json`) report their exit code in the [deno task docs].

Don't worry too much though, Graham (I) realised that a) there was a bug, and b) there's a nicer way to do it. I converted the single command line into a short shell script called [test.sh], and got Deno to run that. It's easier to read, and works properly.

So that felt like a fairly complicated task that held us back from getting on with building the site.

When things like this start to feel difficult, it's often a sign that something's not quite right. What caused the complexity of starting/stopping the server? It's the way we chose to write our test. By requesting a page from a running server, we did get to check that EJS was generating our HTML correctly, and we got to check that the app was running.

But most of the benefit is in checking the complex stuff; whether EJS managed to find our `.ejs` files and convert them into HTML. All this extra work only enabled us to check that Express could send that HTML back to us. That's not really a useful test; we know Express can do that. And we're not likely to mess that up without noticing, as the app will stop loading in our browser.

In future, we expect to change the way we write tests for the code that generates HTML.

[configuration to run tests]: https://docs.deno.com/runtime/reference/continuous_integration/
[deno task docs]: https://docs.deno.com/runtime/reference/cli/task/#syntax
[exit code]: https://docs.deno.com/runtime/reference/cli/task/#exit-status-variable
[test.sh]: https://github.com/Software-Crafters-Manchester/flownami/blob/main/test.sh

## Next time

We're ready to start working on the first feature in the plan we came up with last week (see [[20250130 Planning Release 1]]), so will get started writing some code.
