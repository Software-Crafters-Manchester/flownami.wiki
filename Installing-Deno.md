The official [docs on installing Deno][official docs] are excellent.

If you'd like the short version, read on.

If you're on a Mac and have Homebrew installed you can run:

```sh
brew install deno
```

If you're on Linux (or a Mac that doesn't have Homebrew) you can run:

```sh
curl -fsSL https://deno.land/install.sh | sh
```

It's not generally a good idea to "pipe" scripts that you find on the internet into `sh` like that, but we've checked the code. It will download and install Deno into `~/.deno` (in your home directory).

Windows users should follow the [official docs] (we've not had much experience with it on Windows yet).

If you've installed Deno successfully you should be able to run the `deno` command, like this (the `$` symbol represents the shell prompt in the terminal window; there's no need to type it in yourself):

```sh
$ deno -v
deno 2.1.7
```

[official docs]: https://docs.deno.com/runtime/getting_started/installation/
