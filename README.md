# dbPi Coding Agent

## Introduction

Hello and welcome to my Pi Coding Agent repository. At this point in time I have just a couple of weeks learning about agentic AI and came across [Mario Zechner (badlogic)](https://github.com/badlogic)'s work on Pi. I wanted to have access to different agents and extensions without installing other dependencies. This repository is a minimalist version of the [pi-vs-claude-code](https://github.com/disler/pi-vs-claude-code/) repository. It contains a clean and simple addition of quality extensions created by an expert like [disler](https://github.com/disler).

## Credits

All agents, skills, and extensions included in this repository come from the original [pi-vs-claude-code](https://github.com/disler/pi-vs-claude-code/) repository. I am a complete beginner at this, so I am just sharing this for others who may be interested. I am learning how to use Pi so I want to give a special thanks to [disler](https://github.com/disler) for his contribution and for sharing his knowledge and expertise. I also want to give a special thanks to [Mario Zechner (badlogic)](https://github.com/badlogic) for his contribution and for sharing his amazing work on Pi.

## Installation

To use these agents and skills, you need to have **Pi** installed. You can install it using npm:

```bash
npm install -g @mariozechner/pi-coding-agent
```

Remember to do a **"/login"** and choose your favorite model via **"/model"** in Pi.

For more information and detailed installation instructions, please refer to the official Pi repository:
[Pi Coding Agent](https://github.com/badlogic/pi-mono/tree/main/packages/coding-agent)

## Setup

To use this configuration:

1. Copy the `agent/` and `agents/` folders from this repository.
2. Paste them into your own `~/.pi` directory (usually located at `C:\Users\<YourUsername>\.pi` on Windows or `~/.pi` on macOS/Linux).
3. Restart your Pi instance.

## Usage Examples

You can use the extensions by passing them to the `pi` command using the `-e` flag. Here are a few examples:

- To use the minimalist UI:

  ```bash
  pi -ne -e ~\.pi\agent\extensions\minimal.ts
  ```

- To use the agent-team and tool-counter extensions together:

  ```bash
  pi -ne -e ~\.pi\agent\extensions\agent-team.ts -e ~\.pi\agent\extensions\tool-counter.ts
  ```
