---
name: video-review
description: Mine YouTube videos (or podcasts and other long transcripts) for ideas to improve your Claude setup - get the transcripts, summarise each, map ideas to existing skills, new skills, rules and setup changes. Use for /video-review or when given video links to review for skill ideas.
argument-hint: "<video URL> [<video URL> ...] | --playbook <URL or file>"
---

# Video review

Turn one or more videos into a short, checked list of changes worth making to the Claude setup. Report only. Do not change any skill, rule or setting unless the user asks after reading the report.

## Step 1. Get each transcript

Try these in order and stop at the first that works:

1. **The user gave a transcript or file.** Use it.
2. **Built-in browser** (the Claude desktop app's browser pane). Cloud containers usually cannot reach youtube.com, so start here for YouTube. For each video, open it with `navigate`, then run this in `javascript_tool`:

   ```js
   await new Promise(r => setTimeout(r, 4000));
   document.querySelector('#expand')?.click();
   await new Promise(r => setTimeout(r, 1000));
   [...document.querySelectorAll('button')].find(b => b.innerText.trim() === 'Show transcript')?.click();
   await new Promise(r => setTimeout(r, 6000));
   const segs = [...document.querySelectorAll('ytd-transcript-segment-renderer, transcript-segment-view-model')]
     .map(s => s.innerText.split('\n')
       .filter(l => !/^\d+:\d+(:\d+)?$/.test(l.trim()) && !/seconds?$|minutes?,/.test(l))
       .join(' '));
   document.title + '\n' + segs.join(' ');
   ```

   Reuse the same tab for every video. If the result is empty, wait a few seconds and run it again once.
3. **Local tools** (`yt-dlp --write-auto-subs --skip-download`, or `youtube-transcript-api`) where the network allows youtube.com.
4. **No transcript available.** Say so for that video and carry on with the others. Never summarise from the title or description alone.

**Close the browser when done.** Close every tab you opened (closing the last tab closes the pane).

## Step 2. Know the current setup

Before mapping ideas, find out what already exists, so the report flags only what is new:

- skills: your skills folder (`~/.claude/skills`, or wherever you keep the source copy), and the claude.ai skills listed in the session;
- rules: `~/.claude/rules` and the global `~/.claude/CLAUDE.md`;
- earlier reviews and decisions: memory, and any earlier video-review report it points to.

If a source cannot be reached, say which one, and work from the rest.

## Step 3. Summarise each video

Per video, in 3 to 6 lines: title, what it covers, and the ideas that could matter to this setup. Skip sponsor reads, hype and personal anecdotes. Name the presenter's claims as claims (for example "the presenter says the agent ran for 30 hours") rather than facts.

## Step 4. Check the claims that would drive a change

For every feature, command or setting you are about to recommend, check it in the official docs (search the web, then read the doc page). Record the link, and any limits the video left out: plan, platform, beta status, cost. Drop or mark as unverified anything you cannot confirm.

## Step 5. Map the ideas

Sort each idea that survives into one of these, and say why in one line:

- **Fits an existing skill.** Name the skill and the step or section it would change.
- **New skill.** Only for a repeatable, multi-step procedure. Give the name and a one-line purpose.
- **Rule.** For a standing behaviour that applies everywhere (style, safety, defaults). Rules live in `~/.claude/rules`.
- **Setup change.** Settings, hooks, MCP servers, status line, plugins.
- **Not for the skills.** Useful elsewhere (for example a personal project idea): say where, in one line.
- **Skip.** Consumer tips or things already covered. Group these in one line; don't list them one by one.

Leave out anything an earlier review already recommended, unless the video adds something new to it.

## Step 6. Report

One message: one line with the overall verdict, then each video's summary, then the mapping grouped as in step 5, with the doc links from step 4. End with the one question that needs an answer (usually which changes to make). Confirm that the browser is closed.

## Playbook mode (`--playbook`)

When the input is long-form material to learn from (podcasts, courses, many hours of talks) rather than ideas for the setup, get the transcripts the same way, then distil them into a dense playbook: the steps in order, the decisions and rules of thumb, mistakes to avoid, and a short checklist. Quote nothing longer than a sentence. Write it to a document, not a long chat message.
