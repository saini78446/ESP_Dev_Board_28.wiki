# Notification API

One PHP file, no database. Any system that can send an HTTP request can push to the clock.

Base URL: `https://YOUR_DOMAIN/notifications.php`

## Keys

| Key | Can do | Where it lives |
|-----|--------|----------------|
| `READ_KEY` | `poll` only | In the clock's firmware |
| `WRITE_KEY` | `push`, `clear`, `list`, and `poll` | Only on the systems that send notifications |

Prefer POST so keys stay out of server access logs. GET also works.

## Actions

### push
`a=push&key=WRITE_KEY&msg=...`

| Param | Required | Notes |
|-------|----------|-------|
| `msg` | yes | Up to 80 characters, printable ASCII only |
| `type` | no | Up to 20 characters, shown as a prefix (`Teams: ...`) |
| `id` | no | Up to 40 characters. Pushing the same `id` again replaces the old item. Default is a hash of type + msg |
| `ttl` | no | Seconds until it expires. Default 86400 (24h), range 60 to 604800 |

Up to 50 items are kept. The newest is shown on the clock.

### clear
`a=clear&key=WRITE_KEY` clears everything. Add `&id=...` or `&type=...` to clear only matching items.

### list
`a=list&key=WRITE_KEY` returns all live items as JSON. Useful for debugging.

### poll
`a=poll&key=READ_KEY` returns plain text. Line 1 is the count, line 2 (if any) is the newest message:

```
2
Teams: Message not replied
```

An empty hub returns just `0`.

## Responses

| Response | Meaning |
|----------|---------|
| `ok` (200) | push or clear succeeded |
| `forbidden` (403) | wrong or missing key |
| `msg required` (400) | push without `msg` |
| `unknown action` (400) | bad `a` value |

## Integration pattern

The easiest reliable pattern is: a script checks a condition on a schedule, **pushes with a fixed `id`** while the condition is true, and **clears that `id`** when it is resolved. A fixed `id` means repeated runs never stack up duplicates.

```bash
# Example shape, run from cron every few minutes
if [ "$UNREAD" -gt 0 ]; then
  curl -s -d "a=push&key=WRITE_KEY&type=Email&msg=$UNREAD unread&id=email" https://YOUR_DOMAIN/notifications.php
else
  curl -s -d "a=clear&key=WRITE_KEY&id=email" https://YOUR_DOMAIN/notifications.php
fi
```

```python
import requests
requests.post(
    "https://YOUR_DOMAIN/notifications.php",
    data={"a": "push", "key": "WRITE_KEY", "type": "Teams",
          "msg": "Message not replied", "id": "teams"},
    timeout=10,
)
```

Automation tools that can send a webhook or HTTP request (workflow tools, scheduled scripts, monitoring alerts) can use the same call.

## Notes

- Use HTTPS. The clock skips certificate verification to stay light, but your write key should never travel over plain HTTP.
- The data file (`notif_store.php`) starts with a PHP `exit` line so it cannot be downloaded. Don't remove that line.
