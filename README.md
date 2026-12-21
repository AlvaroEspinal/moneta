<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/page/header-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="docs/page/header-light.png">
    <img src="docs/page/header-light.png" alt="Moneta. A searchable memory for your Mac." width="900">
  </picture>
</p>

Moneta is a private Mac app that remembers what you saw on screen, so you can find it, ask about it and pick up where you left off.

## Never lose anything again

Remember a few words but not the app? Search your screen history, memories and chats on your Mac, no AI key needed. With your OpenRouter key, ask a question in plain words and Moneta answers from your memories and shows its sources.

![Adding Friday to a search for Harbor finds the office note about closing at noon. Then Moneta answers what changed about Fridays at Harbor Dental and cites the office hours memory.](docs/page/find.gif)

## Pick up where you left off

With an OpenRouter key, Moneta writes a memory for each 15 minutes of work, with the decisions made and the next steps. Open one from Timeline and check off follow-ups as you go.

![A memory opens from Timeline, showing the Friday decision and a follow-up being checked off.](docs/page/rollup.gif)

## Transcribed on your Mac

Record a voice note and Moneta transcribes it on your Mac with Apple's on-device speech model (macOS 26 or later), then writes a summary of decisions and action items, also on your Mac. Neither step needs an AI key. Recording Zoom, Meet and Teams calls is coming in a later update.

![A voice note stops recording, is transcribed on this Mac, and its summary lists the Friday decision and the booking form action item with links into the transcript.](docs/page/meetings.gif)

## Skills proposed from your repeated work

Choose the apps and sites that count as work. Moneta spots tasks you repeat and drafts a skill from the steps it saw. It never installs or runs one, so you review it first.

![A proposed skill for checking office hours reveals its browser steps and changes from Not reviewed to Reviewed.](docs/page/skills.gif)

## The agent: Moneta Actions

Moneta is starting to act for you, one checked step at a time. In this first stage, an experimental switch in Settings adds Actions practice to the Power Menu, which opens a practice form in Moneta's own window. You see the plan, press Go, and Moneta fills in the form while you watch, checking each step with a separate reading. Stop or Escape ends the run, and it touches nothing else.

![The practice plan types Harbor Dental in Client name and presses Add. Each step turns to Done and checked, ending with 2 of 2 done and checked.](docs/page/actions.gif)

## Capture Workflow

Record a task once and turn it into a skill. A small bar counts your steps as you work, with buttons to pause, add a note or stop. Afterwards you review every step, cover anything private and save it as a skill to add to Claude Code or keep as a file. Start a capture from Moneta or with a keyboard shortcut you choose. Capture Workflow needs macOS 27.

![The Capture Workflow bar counts steps as Friday closing time changes to noon on an example.com form.](docs/page/workflow.gif)

## See what your AI tools did

Turn on AI work and choose which tools to count. Compare token and skill use, then check completed tasks, actions, and running time where available.

![The weekly token total opens to show separate Claude and Codex counts. All figures are examples.](docs/page/usage.gif)

*These [demos](docs/page/README.md) use Moneta views and fictional data. See [what can leave your Mac](docs/EGRESS.md).*

## Install

1. Open the [latest release](../../releases/latest) and, under **Assets**, click the zip whose name starts with **Moneta** to download it.
2. In Downloads, double-click the zip. A Moneta app appears next to it.
3. Drag Moneta into your **Applications** folder. Moneta only opens from there.
4. Open Moneta from Applications. macOS says it can't check the app. Click **Done**.
5. Open **System Settings**, then **Privacy & Security**. Scroll down and click **Open Anyway** next to Moneta. Enter your Mac password. This button only shows for about an hour after step 4.
6. Moneta opens. Follow its setup and allow what it asks for, such as Screen Recording.

## Use it with Claude

Install the Claude desktop app first. Then, in Moneta, open **Connect** and click **Install in Claude**.

**On a Claude Team or Enterprise plan,** Claude only allows extensions your organization's Owner has added. The Owner opens **Organization settings > Connectors > Desktop**, clicks **Add custom extension**, picks the Moneta extension file (Moneta's Connect page has a **Save extension file** button), then chooses **Add to team**. Everyone then installs Moneta from Claude's extension list.

**Using Claude Code or another coding agent?** In Moneta's Connect page, click **Copy setup prompt** and paste it into your agent. It sets up Moneta and checks that it works.

## Updates

Moneta checks this page for new versions. When one is ready, you get a notification and an **Update** button. One click downloads it, checks it, and restarts Moneta. Your memories and settings stay as they are.

This page holds downloads only. Questions go to the person who shared the link.
