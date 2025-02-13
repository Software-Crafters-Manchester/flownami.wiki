At [[last week's meetup|20250123 Creating the Deno Project]] we created a new Deno project and installed Express.js and the EJS templating engine into it.

The goal for this week's session was to work out what we thought a task management app like Flownami might be able to do, and which features we thought we should include in our initial release.

We started out by imagining that we were building a board that would only be used by a single user, in order to help keep us focused on basic features to start with.

We all wrote down our ideas on sticky notes and stuck them on the wall. We grouped them together, then moved things that we thought we could put off until later higher up the wall.

[[/images/20250130-potential-features.jpg|Sticky notes on the wall]]

The things we felt we needed in a first release ended up towards the bottom. 

We identified the following as our top priorities (you can see them in the lower middle of the photo):

- Display a board (with multiple columns) in a web page
- Add a task to a column
- Move tasks between columns
- Editing the text of a task

## Terminology

We chatted about what we should call the tasks. Other candidates were "card", "ticket", "story", and "item". We settled on "task" because it's quite generic, but is still related to the domain (unlike "item", which could refer to anything).

## Next time

We hope to setup Continuous Integration (Deno document how to do it) and then make a start writing some HTML to display columns on a web page.