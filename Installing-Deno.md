The Deno [docs on installing Deno] are excellent.

If you'd like the short version, if you're on a Mac and have Homebrew installed can run:

```sh
brew install deno
```

If you don't have Homebrew, or are on Linux, you can run:

```sh
curl -fsSL https://deno.land/install.sh | sh
```

Deno will be downloaded and installed into the `~/.deno` directory.

Windows users should check the Deno docs (we've not had much experience with it on Windows yet).

If you've installed Deno successfully you should be able to run the `deno` command, like this (the `$` symbol represents the shell prompt in the terminal window):

```sh
$ deno -v
deno 2.1.7
```

[docs on installing Deno]: https://docs.deno.com/runtime/getting_started/installation/
