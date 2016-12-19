This page describes how to manage plugins with zplug. We will go over the
available tags and some features such as expressing dependencies, and provide
you with a sample `.zshrc` to get you started with your customization.

* [Basic Usage](#basic-usage)
* [Subcommands](#subcommands)
* [Using Tags](#tags)
    * [`as`](#as-tag)
    * [`use`](#use-tag)
    * [`from`](#from-tag)
    * [`at`](#at-tags)
    * [`rename-to`](#rename-to-tag)
    * [`if`](#if-tag)
    * [`hook-build`](#hook-build-tag)
    * [`hook-load`](#hook-load-tag)
    * [`frozen`](#frozen-tag)
    * [`on`](#on-tag)
    * [`lazy`](#lazy-tag)
    * [`nice`](#nice-tag)
    * [`ignore`](#ignore-tag)
    * [`depth`](#depth-tag)
* [Using zstyle](#using-zstyle)
* [Sample `.zshrc`](#sample-zshrc)

## Basic usage
The very basic format for telling zplug to manage a **package** is:

```zsh
zplug "USERNAME/REPONAME"
```

This needs to go after sourcing zplug and before calling `zplug load`. The
following example shows this in action, as well as a useful mechanism to
download zplug automatically if it's not installed.

#### Examples
```zsh
# Check if zplug is installed
if [[ ! -d ~/.zplug ]]; then
  git clone https://github.com/zplug/zplug ~/.zplug
  source ~/.zplug/init.zsh && zplug update --self
fi

# Essential
source ~/.zplug/init.zsh

# Make sure to use double quotes to prevent shell expansion
zplug "zsh-users/zsh-syntax-highlighting"

# Add a bunch more of your favorite packages!

# Install packages that have not been installed yet
if ! zplug check --verbose; then
    printf "Install? [y/N]: "
    if read -q; then
        echo; zplug install
    else
        echo
    fi
fi

zplug load
```

## Subcommands

zplug subcommands can be invoked with `zplug <command name> [options]`. Custom external commands can be used as well by creating a `zplug-mycmd` executable file and putting it in your `$PATH`, which can be invoked with `zplug mycmd`. The executable file doesn't need to be written as a shell script: it can be anything as long as it's executable.

|  Command  | Description | Options |
|-----------|-------------|---------|
| `install` | Install packages in parallel | `--verbose`,`--select` |
| `load`    | Source installed plugins and add installed commands to `$PATH` | `--verbose` |
| `list`    | List installed packages (more specifically, view the associative array `$zplugs`) | `--select` |
| `update`  | Update installed packages in parallel | `--self`,`--select` |
| `check`   | Return true if all packages are installed, false otherwise | `--verbose` |
| `status`  | Check if the remote repositories are up to date | `--select` |
| `clean`   | Remove orphaned repositories | `--force`,`--select` |
| `clear`   | Remove the cache file | (None) |
| `info`    | Show the information such as the source URL and tag values for the given package | (None) |

## Tags
You can use tags to customize the behavior of zplug. Here is
a list of available tags.

* [`as`](#as-tag)
* [`use`](#use-tag)
* [`from`](#from-tag)
* [`at`](#at-tags)
* [`rename-to`](#rename-to-tag)
* [`if`](#if-tag)
* [`hook-build`](#hook-build-tag)
* [`hook-load`](#hook-load-tag)
* [`frozen`](#frozen-tag)
* [`on`](#on-tag)
* [`lazy`](#lazy-tag)
* [`nice`](#nice-tag)
* [`ignore`](#ignore-tag)

### `as` tag
Possible values: `plugin`, `command`

Default value: `plugin`

#### `plugin`
zplug will source `*.zsh` or `*.plugin.zsh` files in the root of the project
directory by default, unless a pattern is specified with the `use` tag.

##### Examples
* [mollifier/zload](https://github.com/mollifier/zload)
    - lets you load functions as autoloading functions.

```zsh
zplug "mollifier/zload", as:plugin
# Same as:
zplug "mollifier/zload"
```

#### `command`
zplug will use the package as a command and adds it to `$PATH`.

##### Examples
* [k4rthik/git-cal](https://github.com/k4rthik/git-cal)
    - lets you see a GitHub contribution-like calendar with the `git-cal`
      command.

```zsh
zplug "k4rthik/git-cal", as:command
```

### `use` tag
Default value: `"*.zsh"`

Use this tag if the file(s) you want to source do not match the default
pattern `*.zsh` or if there are directories that you want to add to your `$PATH`.

#### Examples
* [rupa/z](https://github.com/rupa/z)
    - make it easier to `cd` into "frecent" directories.
* [rcmdnk/sentaku](https://github.com/rcmdnk/sentaku)
    - easily make sentaku (selection, 選択) windows in terminal.
* [tcnksm/docker-alias](https://github.com/tcnksm/docker-alias)
    - Docker alias and functions.

```zsh
# Source a file that isn't a .zsh file
zplug "rupa/z", use:z.sh
# Specify relative directory to add to $PATH
zplug "rcmdnk/sentaku", as:command, use:"bin/*"
# Source someone else's zshrc
zplug "tcnksm/docker-alias", use:zshrc
# Use someone else's commands
zplug "Jxck/dotfiles", as:command, use:"bin/{histuniq,color}"
```

### `from` tag
Specify where to get the package from.

Possible values: `github`, `bitbucket`, `oh-my-zsh`, `gh-r`, `gist`,
`local`

Default value: `github`

* `github`
    - the repo is hosted on [GitHub](https://github.com).
* `bitbucket`
    - the repo is hosted on [Bitbucket](https://bitbucket.org).
* `oh-my-zsh`
    - plugin is included in [Oh My Zsh](https://github.com/robbyrussell/oh-my-zsh).
* `gh-r`
    - grab binaries from GitHub Releases.
* `gist`
    - the file is on [GitHub Gist](https://gist.github.com).
* `local`
    - have zplug manage files on your local file system

Note that with `from:gh-r`, zplug tries to guess the file to use from your OS and architecture. If that doesn't work out well, please use the `use` tag to explicitly tell zplug which file to use.

#### Examples
* [peco/peco](https://github.com/peco/peco)
    - Simplistic interactive filtering tool
* [monochromegane/hoi](https://github.com/monochromegane/hoi)
    - An easy file/message transfer tool using http file server.

```zsh
# from:gh-r
zplug "peco/peco",          as:command, from:gh-r
zplug "monochromegane/hoi", as:command, from:gh-r, use:"*darwin_amd64*"
# from:oh-my-zsh
# Note: see also the "nice" tag section when using completions from Oh My Zsh
zplug "plugins/git",  from:oh-my-zsh, as:plugin
zplug "plugins/brew", from:oh-my-zsh
# from:gist
zplug "b4b4r07/79ee61f7c140c63d2786", from:gist, as:command, use:"*.sh"
# from:local
zplug "~/.local_zshrc", from:local
```

### `at` tags
Specify the branch/tag or the commit that you want to use.

#### Examples
* [mollifier/anyframe](https://github.com/mollifier/anyframe)
    - peco/percol/fzf wrapper plugin for zsh
* [petdance/ack2](https://github.com/petdance/ack2)
    - grep-like tool for searching large source trees

```zsh
# Note: commacd is only available for bash, but shown for the sake of demo
zplug "shyiko/commacd",     at:develop
zplug "mollifier/anyframe", at:4c23cb60
zplug "petdance/ack2",      as:command, at:2.14
```

### `if` tag
Source or add to `$PATH` only if the conditions are met.

#### Examples
```zsh
# Use lib/clipboard plugin only on Mac
zplug "lib/clipboard", from:oh-my-zsh, if:"[[ $OSTYPE == *darwin* ]]"
```

### `rename-to` tag
Use this tag if you have a specific name that you want to install the package
as. This tag should be used only with `as:command`.

#### Examples
* [b4b4r07/emoji-cli](https://github.com/b4b4r07/emoji-cli)
    - Emoji completion on the command line

```zsh
# Install if jq command is not installed and rename JSON.sh to jq
zplug "dominictarr/JSON.sh", as:command, if:"(( ! $+commands[jq] ))", rename-to:jq
# Install if jq is available
zplug "b4b4r07/emoji-cli", as:command, if:"(( $+commands[jq] ))"
# Rename fzf-bin to fzf
zplug "junegunn/fzf-bin", from:gh-r, as:command, rename-to:fzf
```

### `hook-build` tag
Specify commands to run after installation or update.

#### Examples
* [tj/n](https://github.com/tj/n)
    - Node version management

```zsh
# Install the n command
zplug "tj/n", hook-build:"PREFIX=$ZPLUG_HOME make install"
# But this is probably better since zplug can remove it when uninstalling
zplug "tj/n", as:command, use:bin/n
# Make all .sh files executable and add them to $PATH
zplug "b4b4r07/hello_bitbucket", \
    as:command, \
    from:bitbucket, \
    hook-build:"chmod 755 *.sh", \
    use:"*.sh"
```

### `hook-load` tag
Specify commands to run after loading. This can be used, for example, to initialize themes.

TODO: Some examples?

### `frozen` tag
Default value: `0`

Don't update unless explicitly specified.

#### Examples
```zsh
zplug "b4b4r07/enhancd", frozen:1, at:v1
```
## `on` tag
You can specify the order in which packages are loaded.

```zsh
zplug "b4b4r07/emoji-cli", if:"which jq"
# This can be rewritten as the following:
zplug "stedolan/jq", \
    from:gh-r, \
    as:command, \
    rename-to:jq, \
    on:"b4b4r07/emoji-cli"
```

### `lazy` tag
Adds to `fpath` and uses `autoload` to load the function at the time of use. See the zsh [man page for functions](http://zsh.sourceforge.net/Doc/Release/Functions.html) for more details about autoloading.

### `nice` tag
Possible values: an integer in range \[`-20`, `19`\] (inclusive)

Default value: `0`

Set the priority of the plugin. Plugins with higher niceness are loaded after
plugins with lower niceness. Niceness of 10 or higher results in plugins being
loaded after compinit is called.

#### Examples
* [knu/z](https://github.com/knu/z)
    - A fork of [rupa/z](https://github.com/rupa/z) with much improved
      zsh/bash completion and better results

```zsh
# Source after compinit to enable completion
zplug "knu/z", use:z.sh, nice:10
```

### `ignore` tag
Specify file(s) to ignore, relative to the project root. For oh-my-zsh plugins
(i.e. when using `from:oh-my-zsh`), the project root is
`$ZPLUG_HOME/repos/robbyrussell/oh-my-zsh`

There is no need to specify the ignore tag if the plugin directory you want to
load doesn't have any `*.zsh` files (for example, only has files that start
with an underscore like `_foo` for completion).

#### Examples
```zsh
# plugins/golang is a completion plugin written in a .zsh file. There is no
# need to source oh-my-zsh.sh in the project root directory, which overrides
# environment variables and adds functions (see issue #56 for details).
zplug "plugins/golang", from:oh-my-zsh, ignore:oh-my-zsh.sh, nice:10
# There are no .zsh files in plugins/adb so no need to specify nice or ignore
zplug "plugins/adb", from:oh-my-zsh
```

### `depth` tag
The number of commits to include in the cloned repository. 0 means the whole history.

#### Examples
```zsh
zplug "zsh-users/zsh-completions", depth:1
```

## Using `zstyle`
You can use zstyle to change the default values for each tag. The format is:

```zsh
zstyle ":zplug:tag" tag_name new_default_value
```

For example, if you have a lot of commands and not so many plugins, (i.e. if you find yourself specifying `as:command` often), you can do:

```zsh
zstyle ":zplug:tag" as command
```

You can also specify what options to enable in sub shells. Sub shells are used when expanding glob expressions. If you want to use the extended_glob for example, you can do:

```zsh
zstyle ":zplug:config:setopt" only_subshell extended_glob
```

If you set `:zplug:config:setopt same_curshell` to a truthy value (i.e. `true`, `1`, `yes`), zplug will enable the options enabled at the point of sourcing zplug (i.e. at the point of `source $ZPLUG_HOME/init.zsh`).

## Sample `.zshrc`
This is an example `.zshrc` for zplug that demonstrates the use of various
tags.

```zsh
# Check if zplug is installed
if [[ ! -d ~/.zplug ]]; then
    git clone https://github.com/zplug/zplug ~/.zplug
    source ~/.zplug/init.zsh && zplug update --self
fi

# Essential
source ~/.zplug/init.zsh

# What does this do?
zplug "junegunn/fzf-bin", \
    from:gh-r, \
    at:0.11.0, \
    as:command, \
    use:"*darwin*amd64*", \
    rename-to:fzf
# It grabs the binary of fzf-bin version 0.11.0 from GitHub Release and uses
# the file that matches "*darwin*amd64" as a command called fzf!

# Then, source packages and add commands to $PATH
zplug load --verbose
```

### Other people's settings

- [mijime/dotfiles](https://github.com/mijime/dotfiles/blob/d10b40d448aa1387e856aaace2fc1ca3cd8fe2af/.zshrc)
- [jedahan/dotfiles](https://github.com/jedahan/dotfiles/blob/5e05999eb01def82da4b7bade27e7568e1c202cb/home/.zshrc)
- [Shougo/shougo-s-github](https://github.com/Shougo/shougo-s-github/blob/64d1ff893c12439bb0bfdd30b7e48519f8b5711b/.zshrc)
- [vysakh0/dotfiles](https://github.com/vysakh0/dotfiles/blob/7e7df323709a967ce2a3a44a5fedd78b1245f5ae/zsh/zplug.zsh)
- [yutakatay/dotfiles](https://github.com/yutakatay/dotfiles/blob/a9c1dad2b2e72e49445025b3866c08cf3bcffc00/.zshrc.zplug)
- [apod/dotfiles](https://github.com/yutakatay/dotfiles/blob/a9c1dad2b2e72e49445025b3866c08cf3bcffc00/.zshrc.zplug)
- [YOwatari/dotfiles](https://github.com/YOwatari/dotfiles/blob/707602e0b6815ea11c41e2dd5455554997fa6a0a/.cider/symlinks/zsh/.zshrc)
- [miy4/dotfiles](https://github.com/miy4/dotfiles/blob/1227c28d6c4bab288f7aec2f730ae1b61dfaa081/zshrc#L260-L283)
- [tasuten/dotfiles](https://github.com/tasuten/dotfiles/blob/2f1e1ccd5498228b01e53f2ed6ea73f02ec4a78e/.zshrc#L133-L151)
- [Benoth/dotfiles](https://github.com/Benoth/dotfiles/blob/dd31ac680ff88308fa85bb4d28e99ccfc8f18d52/zsh/zplug.zsh)
- [yous/dotfiles](https://github.com/yous/dotfiles/blob/e71898e616deada6d962b667302e6c3cf486b04a/zshrc#L49-L77)
- [atwright147/dotfiles](https://github.com/atwright147/dotfiles/blob/master/.zshrc)
- ...