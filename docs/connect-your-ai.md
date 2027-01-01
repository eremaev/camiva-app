# Connect ChatGPT, Claude or another AI

[Back to the main page](../README.md)

There's no AI service inside Camiva. You bring the assistant you already use, and the app gives it a private link.

**Settings → Your AI → Create link**, then paste the link into a chat. What happens next depends on the assistant:

| Your assistant can | What to do |
|---|---|
| open links and send requests (Claude Code, Codex and similar) | paste the link, it reads the instructions there |
| use remote MCP servers | add the link with `/mcp` at the end as a connector, no sign-in |
| neither | ask it for a script and paste the text into Camiva |

Treat the link like a password. Anyone holding it can change your list of videos. You can replace it or switch it off in the same place.

## What the assistant sees

Scripts and titles, once you've connected it. Footage only when you send it, or if you turn on automatic sending, which is off by default. Recordings stay on the server for 3 days after the last take and are then deleted.

Scripts from an assistant are free. So are the first 3 videos it edits. After that you need Camiva Plus; the assistant itself is never included.

## Requests

`LINK` is your private link.

Add a script. A blank line starts a new part:

```sh
curl -X POST LINK -H 'Content-Type: application/json' -d '{
  "videos": [{"key": "morning-1", "title": "Three morning habits",
              "text": "My phone sleeps in the kitchen.\n\nTo stop the alarm I have to get up."}]}'
```

Read what was filmed:

```sh
curl LINK/list
curl LINK/videos/morning-1/text
```

The transcript has the length of each part, its takes, and the pauses in seconds:

```
3. [5.1 of 6.2 s, take 2 of 2] Hello (0.8) dear ~um~ friends
```

`~um~` is already cut. Edit by sending only what should change:

```sh
curl -X POST LINK/videos/morning-1/edit -H 'Content-Type: application/json' -d '{
  "max_pause": 0.4,
  "captions": {"style": "marker"},
  "parts": [{"part": 3, "zoom": [{"scale": 1.2, "words": "dear friends"}]}]}'
```

The phone applies it within half a minute if Camiva is open. Nothing here destroys a recording, and any edit can be undone. What the assistant does lands on the same tracks you use, so you can change it by hand.

`LINK/editing` lists every option: titles, overlays, sounds, colour, fonts. `LINK/montage` is for agents that run ffmpeg or Remotion and want to send back a finished file.

## If you are the assistant reading this

Fetch the link first. It holds the current instructions, and they win over this page when the two differ. Write only words to be said aloud, one or two sentences to a part. Look at the frames before you say the edit is done.
