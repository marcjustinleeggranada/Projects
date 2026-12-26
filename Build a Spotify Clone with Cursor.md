<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Build a Spotify Clone with Cursor

**Project Link:** [View Project](http://nextwork.ai/projects/ai-workspace-cursor)

**Author:** Granada Marc Justin Lee  
**Email:** granadamarc96@gmail.com

---

I added a song queue to a Spotify clone using Cursor, a code editor with AI (Artificial Intelligence) built in. I described what I wanted and Cursor's agent wrote the code. It took about 60 minutes, and part of that was fixing what the agent broke.

## Setup

Cursor is built on VS Code (Visual Studio Code), so it felt familiar. The difference is that the AI chat is part of the editor and not an add-on.

![Cursor's start screen](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/ai-workspace-cursor_s1q2upload)

I cloned the starter project from GitHub. It's a React and TypeScript app called NextSound. It can use Spotify's API (Application Programming Interface) or run on sample data. I asked the chat to walk me through the folders, then ran it locally.

![NextSound running locally in No API Mode](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/ai-workspace-cursor_s2q3upload)

## Asking for the queue

I planned it in Ask mode first, then gave the agent the plan. My requirements:

- an "Add to Queue" button on each song
- a panel that slides in from the right
- the current song at the top
- songs you can reorder and remove
- nothing outside `package.json`

![The finished queue panel, with one song playing and two up next](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/ai-workspace-cursor_s4q5upload)

## What broke

The first version wasn't good. The "Add to Queue" button was missing, search stopped working, and the main dashboard disappeared.

I told the chat exactly what was wrong and had it look through the files it had changed. Being specific helped. It fixed the layout and got everything working again.

## Hiding files from the AI

Last, I set up two ignore files:

- `.cursorignore` keeps files away from the AI completely. This is the one for `.env` files with keys in them.
- `.cursorindexingignore` only leaves files out of the search index. The AI can still open them if I ask.

I put `node_modules/` in there, so it isn't searching through thousands of files I didn't write.

![.cursorignore with node_modules listed](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/ai-workspace-cursor_s6q4upload)

---

*Project from [NextWork](http://nextwork.ai/projects/ai-workspace-cursor)*
