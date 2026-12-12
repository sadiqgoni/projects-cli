# projects

I have a lot of projects scattered between `~/Desktop`, `~/Projects` and a few other places, and I got tired of `cd`-ing around just to open one in VS Code. So I wrote this.

You save a folder once under a short name. After that you open it from anywhere by name or by number:

```
$ projects -l
  1  blog                 /Users/me/Projects/blog
  2  invoice-app          /Users/me/Desktop/invoice-app
  3  school-erp           /Users/me/Projects/school-erp

$ projects -o 2
```

and VS Code opens `invoice-app` in a new window.

It is a single Bash script. You need macOS, VS Code, and Git if you want the status command.

## Install

```sh
mkdir -p ~/bin
curl -fsSL https://raw.githubusercontent.com/sadiqgoni/projects-cli/main/projects -o ~/bin/projects
chmod +x ~/bin/projects
```

If `~/bin` isn't on your `PATH` yet, add this line to `~/.zshrc` and open a new terminal:

```sh
export PATH="$HOME/bin:$PATH"
```

Check that it worked with `projects help`.

## Usage

Go into a project folder and save it:

```sh
cd ~/Desktop/invoice-app
projects add invoice-app
```

Or save a folder without going into it:

```sh
projects add blog ~/Projects/blog
```

Then:

| Command | What it does |
| --- | --- |
| `projects -l` | List saved projects with their numbers |
| `projects -o 2` | Open project 2 in VS Code |
| `projects -o blog` | Open by name |
| `projects here` | Open the current folder in VS Code |
| `projects -s` | Show `git status` for every saved project |
| `projects -s blog` | Show `git status` for one project |
| `projects -r blog` | Forget a project (the folder itself is not touched) |

The long forms (`add`, `list`, `open`, `status`, `remove`) work too.

`projects -s` is handy at the end of the day to see what you forgot to commit.

## Things to know

- The numbers follow alphabetical order. If you add or remove a project, the numbers after it change, so run `projects -l` when you're not sure.
- Names must be lowercase letters, digits, `-` or `_`.
- The saved list is kept in `~/Library/Application Support/Terminal Projects`, one small file per project. Set `PROJECTS_DIR` to keep it somewhere else.
- If the `code` command is installed, the script uses it. If it isn't, it falls back to `open -a "Visual Studio Code"`.

## Removing it

```sh
rm ~/bin/projects
rm -r ~/Library/Application\ Support/Terminal\ Projects
```

## License

MIT
