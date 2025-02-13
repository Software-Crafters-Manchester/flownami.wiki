## Overview

We're keen that everybody who comes along to the meetup is able to contribute code to Flownami.

We could achieve that by giving everybody access to push their code to the main Flownami repository, but that could take up quite a lot of time at the start of each session.

Instead, we're going to try using one of GitHub's more powerful features: collaborating via forks.

You'll create your own "fork" (i.e. copy) of Flownami on GitHub, and while you're working you'll be able to push your changes to your fork. Once you're happy with them, you can send in any changes that you'd like to share by making a "pull request".

We're going to go through the steps to set this up below, but if you've not used forks before and want to do a bit of reading, GitHub have a good page on how to [fork a repository].

[fork a repository]: https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo

## Creating your fork

Follow the steps below:

1. Navigate to the [flownami repository] in your browser
2. Find the "Fork" button in the row of buttons at the top of the page, and click it
3. You'll be asked to confirm a few settings (the defaults should be fine); click the "Create fork" button at the bottom of the page

If all went according to plan you'll now be looking at a page that shows the Flownami repository, but the URL should look something like:

    https://github.com/youruser/flownami

If you have a look around you'll see that your fork has copies of all the work (and commits) in the Software Crafters (i.e. "upstream") repository.

You'll also be able to see a link back to the "upstream" repository, just under the page's main heading (look for the "forked from" link).

[flownami repository]: https://github.com/Software-Crafters-Manchester/flownami/

## Cloning your fork

Now we need to "clone" the code in your fork (i.e. copy it from GitHub to your computer).

Open a terminal and use `cd` to navigate to a folder where you want to keep the Flownami code. Then run this command, which will create a `flownami` directory:

```sh
git clone https://github.com/youruser/flownami.git
```

Make sure that you replace "youruser" with your GitHub username first!

If you now `cd` into the project directory, you'll find all the project code inside that directory.

```sh
cd flownami
```

## Trying Deno

If you've already worked through the steps in [[Installing Deno]], this would be a good time to test your Deno installation.

We can install the dependencies and try running the tests, like this:

```sh
cd flownami  # if you didn't just do this already
deno install
deno task test
```

Did it work?

## Keeping in sync with "upstream"

When you push or pull commits to/from a Git repository, Git usually makes an assumption about which "remote" repository you want to talk to.

In Git terminology, the concept of another repository on another computer (whether that's on GitHub, or on somebody else's computer) is known as "a remote".

When you clone a repository Git remembers the URL of the repository that you copied it from, and stores that inside your local repository by defining a "remote" called "origin".

You can type `git remote` to list remotes. You'll probably only have one called "origin":

```sh
$ git remote
origin
```

Check which Git repository each of your remotes point to with `git remote -v`:

```sh
$ git remote -v
origin  https://github.com/youruser/flownami.git (fetch)
origin  https://github.com/youruser/flownami.git (push)
```

We're going to add the main Software Crafters repository as another remote. We're going to call it "upstream".

We'll use the upstream remote later on to pull down changes made by other members of the group, to keep our fork up to date.

```sh
git remote add upstream https://github.com/Software-Crafters-Manchester/flownami.git
```

If you check your remotes with `git remote -v` you should see both origin and upstream listed in the output.

Test your connection to the upstream repository by telling Git to fetch any new commits from upstream:

```sh
git fetch upstream
```

It'll print an error if something's not right.

You'll know it works if:

- it prints out information about the commits it retrieved, or
- prints nothing at all, which means there were no new commits to fetch.

That's the end of the setup process. You're ready to make a branch and start coding...
