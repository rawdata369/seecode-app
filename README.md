# seeCode

***Look, don't touch.*** A viewer for code and text files, by [RawData Studio](https://rawdatastudio.com).

seeCode shows a file in its syntax and keeps showing it as it changes, while your IDE or an agent works on it somewhere else. It is a viewer, not an editor: it cannot change the file you are looking at. Mark the lines that matter and write notes on them; they stay with seeCode, follow their lines as the file changes, and never go into your file. For the Mac first, then Windows, then Linux.

**Version 0.1** · for Macs with Apple Silicon · [Download it from seecode.app](https://seecode.app), free for 14 days

> This repository is seeCode's public home: screenshots, progress, and a place for your questions and ideas. The app's source code is private while we build it.

![Rust in its colours with marks and a note, and the Marks panel listing every marked file](media/marks-panel.png)
*A Rust file in four open tabs, two marked blocks, a note, and the Marks panel with every mark in three files.*

## The Idea
- **A viewer, never an editor**: every programming language shown in its syntax, with no way to change the file
- **Never disturbs the file**: watch a file while it is being edited elsewhere, and it carries on as if you were not there
- **A peek at live work**: see what your IDE and your agent are doing to a file as they do it
- **Notes and marks**: write on top of what you see; your notes stay with seeCode and follow the file as it changes
- **Workspaces**: open a whole project, as you would in VS Code, and watch your agent's progress across it
- **Marks your agent can read**: point out the lines that matter, and your agent reads them with your notes
- **Open in your IDE**: one step from looking to editing, in the IDE you already have
- **Know the file**: whether it is open somewhere else, and its history on your system

## What's Built So Far
In seeCode 0.1, on the Mac:
- **Open a file** and see it in its colours, in 220 languages, with line numbers, in light or dark
- **Watch it change**: edits made in your editor or by an agent appear as they are saved, and the screen stays on the lines you were reading; a bar beside the line numbers shows what the last save changed
- **Choose how live each tab is**: Hold keeps your place; Follow goes to each change once the agent stops writing (and you let go of the mouse) and lights it; Pause freezes the view and counts the changes waiting, landing them all when you resume
- **Open many files in tabs**: a tab shows a dot when its file changed while you were looking at another
- **Choose how code looks**: six themes, each with a light and a dark side that follow your Mac (seeCode, GitHub, Solarized, One Half, Gruvbox, Catppuccin); SF Mono or any fixed-width font on your Mac; ⌘+ and ⌘− for the size, in View and in Settings
- **Select and copy** the text; there is no way to type into it
- **Open large files**: a 100,000-line file opens at once
- **Mark lines**: click or drag down their numbers. A mark stays with its lines as the file changes around it; if some of its lines change, it stays with the rest, turns orange and says so, and you can attach it where it belongs
- **Keep marks whose lines were deleted**: they are set aside, with a marker where they were and a Set Aside list in the Marks panel; each comes back by itself when its lines return, or you put it on the lines you choose
- **Write notes on your marks** in a popover beside the line; a note icon shows beside the line number
- **Find your marks** in the Marks panel, with Next and Previous Mark and a tick in the scroller where each one is
- **Reach every marked file** from the Marks panel, open or not: a click opens the file at the mark
- **Open the file in your IDE** at the line you are reading, from a line number, or at a mark; every app on your Mac that opens the file is listed, and seeCode remembers the one you chose
- **Open a folder as a workspace**: its files in a sidebar beside the code, what your `.gitignore` leaves out hidden (or greyed, if you choose), kept up as files come and go, with a dot beside each marked file; its tabs and the line you were reading in each come back the next time
- **Watch an agent work across a workspace**: a Changes list above the files shows each one written, added or removed, how long ago and what was working there ("Claude Code"); a dot that fades over five minutes marks each file touched, and git's letters show what differs from your last commit
- **Follow Workspace**: each file opens as it is written, at the lines that differ from your last commit, in one tab that follows along beside your own
- **Let your agent read your marks**: seeCode includes a small read-only MCP server; Marks › Connect an Agent… gives the one command that adds it to Claude Code. Your agent then reads each mark at its lines as the file is now, with your note, and can change nothing
- **Copy your marks as Markdown**: every mark with its lines and your note, ready for a pull request, a chat or a prompt
- **See what is working on the file**: the status line names the agents, editors and terminals working in its folder ("Claude Code and 3 more working here"); a click lists each with its app, its folder and when it started
- **See what last opened or touched the file, and when**: a History panel shows when it was changed, opened, committed and made, and which apps opened it lately; the status line says "Changed 2 minutes ago by Claude Code" when seeCode saw it happen
- **Look back at earlier versions**: those seeCode saw change, your git commits and your Time Machine backups; click one to see it against the file now, in its colours, kept up as the file keeps changing
- **Your files stay yours**: marks, notes, workspaces and the versions seeCode saw are kept by seeCode in a store of its own, never in your file or folder, and seeCode has no way to write to a file it shows

## From the Build
<p>
  <img src="media/marks-follow.png" width="49%" alt="A function added above the marks from outside the app: the marks moved down with their lines">
  <img src="media/note.png" width="49%" alt="A note on four marked lines, kept by seeCode, never in the file">
</p>
<p>
  <img src="media/lines-changed.png" width="49%" alt="A change inside a marked block: the mark turns orange, and the panel offers Attach Here">
  <img src="media/every-marked-file.png" width="49%" alt="One file open; the Marks panel lists the marks of the files that are not">
</p>

*A function added from outside the app, and the marks moving down with their lines; a note on a mark; a marked block changed, flagged orange; and every marked file in the panel, open or not. November 2026, work in progress.*

<p>
  <img src="media/workspace.png" width="49%" alt="A workspace while an agent works in it: the Changes list with each file and Claude Code, git's letters and the fading dots">
  <img src="media/follow-workspace.png" width="49%" alt="Follow Workspace: the file the agent just wrote opened at the test it added">
</p>
<p>
  <img src="media/history.png" width="49%" alt="The History panel: the file's last commit against now, the agent's new function added">
  <img src="media/working-here.png" width="49%" alt="The status line's Claude Code working here, and the list it opens">
</p>

*Watching an agent work: the Changes list with what was working there and git's letters; Follow Workspace opening each file as it is written; a file's history with its last commit against now; and what is working in the file's folder. December 2026, work in progress.*

![The same in light mode: Python with two marks, one with a note](media/light.png)
*In light mode: Python with two marks and a note.*

## Roadmap
| Phase | Status |
| --- | --- |
| Foundations | Done · November 2026: a Rust core under a native Mac app; files shown in their colours and followed live; tabs and line numbers; marks and notes that follow their lines, every marked file in one panel; marks whose lines were deleted, kept aside to put back; Hold, Follow and Pause, how live each tab is, with each place a save changed marked apart |
| Workspaces, Open in your IDE, knowing the file | Done · November 2026: workspaces; Open in your IDE at the line you are reading; what is working on the file; what last opened or touched it, and its earlier versions against now |
| Ready to release on the Mac | Under way · December 2026: signed with Apple's Developer ID and notarized, with its icon; a 14-day trial and a licence for your Macs; a workspace that shows your agent's progress, and marks your agent can read; themes, fonts and sizes; your windows back as you left them; **version 0.1 out** as a direct download from seecode.app; next the Mac App Store |
| Windows and Linux | Planned |

## Get Involved
- **Questions, ideas, or just want to say hi?** Start a thread in [Discussions](../../discussions).
- **Feedback on something you've seen?** Open an [issue](../../issues/new/choose).
- **Follow along** at [rawdatastudio.com](https://rawdatastudio.com).
