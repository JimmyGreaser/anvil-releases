# Anvil

A local coding agent for macOS. It runs an open-weights model on your own Mac
and gives it tools to read files, edit files, run shell commands and read the
web. The model and your conversations never leave the machine.

## Download

Get the latest `.dmg` from [Releases](../../releases/latest), open it, and drag
Anvil to your Applications folder.

Anvil updates itself. When a new version is published, the app offers it in the
sidebar.

## Requirements

- A Mac with Apple silicon (M1 or later)
- macOS 13 or later
- Roughly 8 GB of free memory at minimum; Anvil picks a model to fit what you
  have, from a 2.7 GB model on an 8 GB Mac up to a 27B model on 48 GB and above
- 3 GB to 32 GB of disk for the model, downloaded once on first launch

The inference engine is included. There is nothing else to install.

## What it can do

Anvil is an agent, not a chat window. On first launch it tells you plainly that
it edits files and runs shell commands, and it asks for your approval before
each write and each command. It works inside folders you choose, starting with
your Desktop, and refuses every path outside them.

## This repository

This repository holds the releases only. The source is not public.

Third party components shipped inside the app, with their licences, are listed
in `THIRD_PARTY.md` inside the app bundle at
`Anvil.app/Contents/Resources/llama/licenses`.
