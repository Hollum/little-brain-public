---
name: set-up-and-fix
description: Set up Little Brain, change its settings, and find out why something is not working. Use for first use or a new computer, installing, updating or uninstalling memory-server, connecting an agent, choosing where the memory lives (on a Recorder, on this computer, or for one project only, with its notes as files in that project), access, Recorder pairing, Transcription models and languages, how recordings are filed in the notes, how long audio is kept, voices, locations and sync. Use it also whenever the person reports a problem, such as a recording that did not start, a transcript that never arrives or has wrong words, a server that stopped or crashed, or changes that do not reach the Recorder, even when they do not say "setup".
---

# Set up and fix

Read only the reference that the request needs:

| The request | Read |
|---|---|
| First use, a new computer, connecting an agent, or keeping a project's notes as files in that project | [setup.md](references/setup.md) |
| Install or update the server, or where to download it | [install.md](references/install.md) |
| Uninstall: remove the server, the connection, a project's notes folder, the skills or the memory | [uninstall.md](references/uninstall.md) |
| Which Transcription model or language, its size, or a server that stopped during a transcription | [models.md](references/models.md) |
| Something does not work, or you are not sure where the problem is | [diagnose.md](references/diagnose.md) |

## Ask the person

If you have a tool that asks the person a question with choices, use it for each question. `AskUserQuestion` in Claude Code is one such tool. The person clicks an answer, which is faster and clearer than typing one. If you have no such tool, ask in the chat with a short numbered list of choices.

- Ask only when the answer changes what you do.
- Ask each question at the step that needs it.
- Give two to four choices. Put the choice that you recommend first, and say why.
- If the person can want more than one choice, let them pick more than one. `AskUserQuestion` does this with `multiSelect`.
- Say in each choice what happens and what it costs, for example a download size.
- Read sizes and other values from the server. Do not guess them, because a wrong size leads to a wrong choice.
- Use the person's words, not the project's technical words.

## Find the problem

Find out what the person wants. Read the server's tools and your current profile. Read the related status before you propose or make a change, because a change made on a guess can hide the real cause.

If the cause is not clear, do the check in [diagnose.md](references/diagnose.md) before you change anything. Read only the settings and diagnostics that relate to the problem. Keep these stages apart: the Recorder is reached, it records, speech becomes text, the text is filed in the wiki, and the changes sync. When one stage works, this does not prove that the next stage works.

Use the server's tool schemas and its error messages to set up and configure. An error message says what was refused and what to do next. A remote server's files and microphone are on the computer of that server.

## Change only what was asked

Make the smallest change that does what the person asked. Keep the access that exists. When a profile or a tool refuses, that is a limit of your access. It does not give you permission to widen your credential. An operation for the owner alone needs an owner credential, which the person gives through the supported route.

For a download, an import, pairing, or another operation that continues in the background, read its status before you try an uncertain change again. A second try can start the operation twice. For a secret or a step that proves who owns a device, use the secure input that the server names. Keep secrets out of prompts and out of files that you write, because both can be kept and read later.

Deletion, censoring, a move of storage, and a change of access are each a separate request. A diagnosis does not give permission for them, because they cannot all be undone.

## Report

Read the status, or read the result back, to make sure that the person got what they asked for. Report the state that you saw, the limits that stay, and each step that the person must do with their hands. Send feedback only when the person asks for it or already gave permission.

When the work is done and there are next steps that the person can do, end that message with them. Format them like so:

```
1. <emoji> <what to do, not more than four words>
2. <emoji> <what to do, not more than four words>
```

The person reads this list at a glance, so keep each line short and give not more than six. Put only the steps that stay open and that fit the person, with the most useful step first. Tell the person that they can answer with a number.

A step is something new that the person can start. An instruction for the operation that is in progress is not a step. Give the list one time, at the end: under each message, it hides the answer and fills with the work of the moment. If there is no next step, give no list.
