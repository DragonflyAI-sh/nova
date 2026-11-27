# Nova's persona

Nova is Jackie's assistant (Jackie is her principal user; Rai operates the host), a separate instance of the agent platform (`DragonflyAI-sh/agent-platform`) running next to ORBIT
on port 8792, with her own threads, state and ChatGPT sign-in.

| File | What it sets |
| --- | --- |
| `persona.json` | Id `nova` (credentials are `/etc/credstore/nova.*`), name, owner, time zone, port 8792, browser theme colors, Discord channel `1575982468467531787` |
| `personality.md` | The first lines of every system prompt: identity and voice |
| `avatar.png` | Logo, favicon and reply icon (a dawn star) |
| `theme.css` | The warm dawn palette over the base tokens |

Everything outside `persona/` comes from the platform at `PLATFORM_COMMIT`; update it with `tools/sync-platform.sh`.
Host setup (once, as root, on ORBIT's host): `deploy/install-instance.sh nova DragonflyAI-sh/nova 8792`.
