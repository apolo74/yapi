# Yet Another Pi Coding Agent

## Introduction

Hello and welcome to yet another Pi Coding Agent repository. At this point in time I have just a couple of weeks learning about agentic AI and came across [Mario Zechner (badlogic)](https://github.com/badlogic)'s work on Pi. I just wanted to have access to different agents and extensions at the global level without having to install them every time I start a new project. So the universe (or most probably Youtube's algorithm :D) showed me IndyDevDan's customization [video](https://www.youtube.com/watch?v=f8cfH5XX-XU). The current repository is a minimalist version of his [pi-vs-claude-code](https://github.com/disler/pi-vs-claude-code/) work. It contains a clean and simple addition of quality extensions created by an expert like IndyDevDan, a.k.a. [disler](https://github.com/disler).

## Credits

All agents, skills, and extensions included in this repository come from the original [pi-vs-claude-code](https://github.com/disler/pi-vs-claude-code/) repository. I am learning how to use Pi so first a big thanks to [Mario Zechner (badlogic)](https://github.com/badlogic) for his contribution and for sharing his amazing work on Pi. Then I want to give a special thanks to [IndyDevDan](https://github.com/disler) for his contribution and for sharing his knowledge and expertise.

## Installation

To use these agents and skills, you need to have **Pi** installed. You can install it using npm:

```bash
npm install -g @mariozechner/pi-coding-agent
```

Remember to do a **"/login"** and choose your favorite model via **"/model"** in Pi.

For more information and detailed installation instructions, please refer to the official Pi repository:
[Pi Coding Agent](https://github.com/badlogic/pi-mono/tree/main/packages/coding-agent)

## Setup

I'm sure there is a better way to do this, but for now the easiest solution is to copy these two folders into your global pi directory:

1. Copy the `agent/` and `agents/` folders from this repository.
2. Paste them into your own `~/.pi` directory (usually located at `C:\Users\<YourUsername>\.pi` on Windows or `~/.pi` on macOS/Linux).
3. Restart your Pi instance.

**TBD:**

What I would really like to implement is a more sophisticated way to load the extensions, going from this:

```bash
pi -ne -e ~/.pi/agent/extensions/pure-focus.ts -e ~/.pi/agent/extensions/theme-cycler.ts
```

to something like this  :

```bash
pi pure-focus theme-cycler
```

## Extensions

| Extension | Instruction | Tutorial |
|-----------|-------------|----------|
| **Default PI** | `pi -ne` | [Watch](https://youtu.be/f8cfH5XX-XU?t=501) |
| **Pure Focus PI** | `pi -ne -e  ~/.pi/agent/extensions/pure-focus.ts` | [Watch](https://youtu.be/f8cfH5XX-XU?t=579) |
| **Minimal PI** | `pi -ne -e  ~/.pi/agent/extensions/minimal.ts` | [Watch](https://youtu.be/f8cfH5XX-XU?t=635) |
| **Cross Agent PI** | `pi -ne -e  ~/.pi/agent/extensions/cross-agent.ts` | [Watch](https://youtu.be/f8cfH5XX-XU?t=670) |
| **Purpose Gate PI** | `pi -ne -e  ~/.pi/agent/extensions/purpose-gate.ts` | [Watch](https://youtu.be/f8cfH5XX-XU?t=713) |
| **Tool Counter PI** | `pi -ne -e  ~/.pi/agent/extensions/tool-counter.ts` | [Watch](https://youtu.be/f8cfH5XX-XU?t=824) |
| **Tool Counter Widget PI** | `pi -ne -e  ~/.pi/agent/extensions/tool-counter-widget.ts` | [Watch](https://youtu.be/f8cfH5XX-XU?t=878) |
| **Subagent Widget PI** | `pi -ne -e  ~/.pi/agent/extensions/subagent-widget.ts` | [Watch](https://youtu.be/f8cfH5XX-XU?t=986) |
| **Tilldone PI** | `pi -ne -e  ~/.pi/agent/extensions/tilldone.ts` | [Watch](https://youtu.be/f8cfH5XX-XU?t=1211) |
| **Agent Team PI** | `pi -ne -e  ~/.pi/agent/extensions/agent-team.ts` | [Watch](https://youtu.be/f8cfH5XX-XU?t=1810) |
| **System Select PI** | `pi -ne -e  ~/.pi/agent/extensions/system-select.ts` | [Watch](https://youtu.be/f8cfH5XX-XU?t=2035) |
| **Damage Control PI** | `pi -ne -e  ~/.pi/agent/extensions/damage-control.ts` | [Watch](https://youtu.be/f8cfH5XX-XU?t=2158) |
| **Agent Chain PI** | `pi -ne -e  ~/.pi/agent/extensions/agent-chain.ts` | [Watch](https://youtu.be/f8cfH5XX-XU?t=2196) |
| **Meta PI (Pi Pi)** | `pi -ne -e  ~/.pi/agent/extensions/pi-pi.ts` | [Watch](https://youtu.be/f8cfH5XX-XU?t=2596) |

## Usage Examples

You can use the extensions by passing them to the `pi` command using the `-e` flag. Here are a few examples:

- To use the minimalist UI:

  ```bash
  pi -ne -e ~\.pi\agent\extensions\minimal.ts
  ```

- You can activate multiple extensions at once. For example, to use the agent-team and tool-counter extensions together:

  ```bash
  pi -ne -e ~\.pi\agent\extensions\agent-team.ts -e ~\.pi\agent\extensions\tool-counter.ts
  ```
