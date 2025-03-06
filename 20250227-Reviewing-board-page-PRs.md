Last week (see [[20250220 Continue HTML and CSS for board page]]) we were coding in small teams, working on our first story: [Display board with dummy data].

## Reviewing the PRs

We'd split up to work on the story in small groups, and two of those groups had submitted pull requests:

- [#8 from group 1](https://github.com/Software-Crafters-Manchester/flownami/pull/8/files) (submitted by Will)
- [#9 from group 2](https://github.com/Software-Crafters-Manchester/flownami/pull/9/files) (submitted by Boki)

The two groups had taken different approaches, and it was quite interesting to chat through them. Will and Boki walked us through their pull requests.

Will's group had used the example CSS that was provided in [the story], which meant they were able to focus on:

- Splitting the full web page up into multiple templates
- Moving the names of columns and tasks into a JavaScript object, and generating the HTML dynamically from that object

They'd also written [semantic HTML], which is always worth the effort.

Boki's group:

- Wrote their own CSS (which Boki said took up quite a lot of time, which meant they didn't get a chance to move on to semantic HTML and refactoring)
- Used far fewer HTML files

While chatting about the pros and cons of these different approaches, we mentioned:

- The version with fewer HTML files made the app look simpler
- The HTML in the version with more files was quick to understand (the HTML in the `task.ejs` file is for the task, `column.ejs` is for the column, etc.)
- The convention of putting the main code for the /board page in `board/index.js` is a bit odd, but it is a common convention in the JavaScript ecosystem. It's used when a directory of files are used to generate a single page, and you need a single file to serve as the "entry point".
- Will's group added a second `partials` directory, inside `board`; if we had a lot more of these cropping up then all those directories with the same name might get a bit confusing. On the other hand, are we likely to need any more on this project? Probably not.

After a lot of chat, we decided to move forwards with the pull request that Will's team came up with. We only made a few modifications before we merged it:

- We moved the `<li>` tags that were inside `column.ejs` and `article.ejs` outside of those templates, so that they'd be reusable in another context (i.e. when not in a list) without the need to modify them.
- We deleted extra assertions that checked that the hard-coded column and task names appeared on the web page. We didn't feel they were adding any value (we already have an assertion that checks the page is loading successfully), and those assertions will break the moment we start building the board from real data.

## Next time

We'll need to work out what's in our next story, so will be referring back to our notes from our planning session: [[20250130 Planning Release 1]].

[Display board with dummy data]: ../issues/5
[the story]: ../issues/5

[semantic HTML]: https://web.dev/learn/html/semantic-html
