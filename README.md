# ask-claude

A command-line script that takes a question as an argument, sends it to the
Claude API, and prints the answer in the terminal.

## Requirements

- Node.js 20 or newer
- An API key from [console.anthropic.com](https://console.anthropic.com)

The API key needs its own Anthropic account with credit on it. A Claude.ai
subscription does not include API access — these are separate products.

## Setup

```
git clone https://github.com/YOUR-USERNAME/ask-claude.git
cd ask-claude
npm install
```

## Configuration

The script reads your API key from the `ANTHROPIC_API_KEY` environment
variable, so the key stays out of the source code and out of Git.

**Windows (PowerShell):**

```
setx ANTHROPIC_API_KEY "your-key-here"
```

`setx` only affects terminals opened *after* you run it. Close your terminal
and open a new one before running the script.

**macOS / Linux:**

```
export ANTHROPIC_API_KEY="your-key-here"
```

`export` lasts only for the current terminal session. To make it permanent,
add that line to `~/.bashrc` or `~/.zshrc`.

To confirm it worked, open a fresh terminal and print it back:

```
echo $ANTHROPIC_API_KEY        # Git Bash, macOS, Linux
echo $env:ANTHROPIC_API_KEY    # PowerShell
```

## Usage

```
node ask.js "your question here"
```

Wrap the question in quotes. Without them, characters like `?` and `!` are
interpreted by the shell instead of being passed to the script.

Example:

```
node ask.js "What is a REST API?"
```

<!-- TODO: run the command above, then paste your real terminal output here. -->

## How it works

The question is read from the command-line arguments, sent to the Claude
Messages API using the official Node SDK, and the text of the response is
printed between two rules. The script exits with an error message if no
question is given or if `ANTHROPIC_API_KEY` is not set.
