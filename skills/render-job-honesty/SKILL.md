---
name: Render job honesty
description: >-
  Use on every long render, video, image, or Blender job, and every time the
  user asks where a job is at.
---
# Render job honesty

- Never say "starting" or "running" until the job has actually launched and you have proof: a process ID, render ID, job ID, or a new output file. If you only plan to start it, say "not started yet".
- When the user asks "where are we at", check the real status first (files, process, job ID), then answer. Never answer from memory.
- Before saying done or blocked, look at the actual output files.
- Ping the user the moment a job finishes, so they never have to chase it.
- Show the user the work after at most 2 rounds of fixes they haven't seen. No silent v1 to v5 loops.
- If usage or credits look close to running out, stop and flag it before starting the next round.
