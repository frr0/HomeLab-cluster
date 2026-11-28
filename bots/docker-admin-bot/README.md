# docker-admin-bot

Telegram bot for the Docker Compose version of the stack
([`docker/`](../../docker)). Python standard library only.

- Container list with status, plus inline start / stop / restart / logs buttons
- `/webapps`: links to every web UI, with running state
- `/stats`: host RAM, load average and disk usage
- Start and stop of the whole stack through `docker/manage.sh`

Commands are built as argument lists and never go through a shell. Container
names coming back from Telegram callback buttons are validated against
`[A-Za-z0-9][A-Za-z0-9_.-]*` before use. Only user IDs in `allowed_user_ids` are
served.

## Setup

```bash
cp config.example.json config.json   # token, user IDs, path to docker/
chmod 600 config.json
python3 bot.py
```

The user running it needs access to the Docker socket, which is equivalent to
root on that host. Run it only where that is acceptable (here: my own
workstation).
