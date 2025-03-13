Last week (see [[20250227 Reviewing board page PRs]]) we wrapped up our first story (displaying the board), so it was time to write a new one this week.

The next logical thing to do (see [[20250130 Planning Release 1]]) is to build a way of adding a new task to our board.

We spent a good chunk of time talking about how we might do this. Two options we considered were:

1. Open a dialog overlaid over the Kanban board, prompting the user to enter a title for the new task, saving the task and closing the dialog when they click a Save button
2. Very similar to option 1, only prompting the user to enter the title on a new page, rather than in a dialog

Option 1 feels like a smoother user experience.

Option 2 is quicker to implement — we only need to write HTML for a `<form>` tag, and some code on the server to create the new task.

We discussed the pros and cons of each approach, and went with option 2. The benefits of putting the form on a separate page are:

- The implementation is significantly simpler, which means we'll get it done sooner. That will free us up to work on the next feature sooner, which means we'll get to try our app sooner, which will give us feedback about the decisions we've made so far. Working this way (delivering as thin a slice of a feature as possible). Teams that work this way have a real competitive advantage — they adapt faster and generally arrive at a working product sooner.
- A user will still be able to add a task if/when their browser is unable to execute JavaScript (this happens more often than you might expect)

[more often]: https://adamsilver.io/blog/javascript-isnt-always-available-and-its-not-the-users-fault/

We sketched our ideas on the whiteboard. It might not all make sense unless you were there, but it should give you a rough idea of what we were thinking.

[[/images/20250306-new-task-sketch.jpg|Whiteboard sketch showing our plan]]

See the [Add new task to first column] story for more details (Graham wrote this up afterwards).

We didn't wait for the story to be written, and people paired up and started building.

## Next week

We'll be carrying on building these pages. See the [story] for a load more detail on the specifics with advice on how to approach it.

[Add new task to first column]: ../issues/16
