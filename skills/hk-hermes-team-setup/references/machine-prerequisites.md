# Prerequisites on a new machine

Apply only the missing parts.

## Model login
The user does it: `hermes model` (a subscription login needs browser approval). Check: `hermes config get model`.

## Gateway as a persistent service (Linux)
A manually started gateway can exit when idle.
```bash
hermes gateway install --start-on-login --no-start-now
systemctl --user status hermes-gateway
```
With `gateway.multiplex_profiles: true`, one gateway serves every profile.

## Restarting from inside the gateway
An agent cannot restart its own gateway directly: that cuts off its own turn and Hermes may block the command. Ask the user to run `hermes gateway restart` from a shell outside the gateway, or from the app. Verify the result from the log afterwards.

## Telegram
- One bot per machine: two gateways using the same token conflict.
- Easy path: in the app, Messaging → Telegram → Create with QR.
- A user who enters the token by hand also needs `TELEGRAM_ALLOWED_USERS` and `TELEGRAM_HOME_CHANNEL` (their numeric ID): `hermes config set TELEGRAM_ALLOWED_USERS <id>`.
- Check: `telegram connected` in the log and a message arriving on the phone.

## Shared memory (Hindsight)
```bash
hermes plugins install hindsight
hermes plugins enable hindsight --no-allow-tool-override
hermes config set memory.provider hindsight
hermes memory status
```
- A non-interactive `install` skips the dependencies; run `enable` separately, then restart the gateway.
- Settings live in `~/.hermes/hindsight/config.json` (server address, bank, key; mode 600). Copy it from a working machine over SSH/scp, or let the user run `hermes memory setup`. Never print the key.
- A blank profile is not connected to the shared memory. If wanted, set it up with `-p <name>` and tell the user it writes to the same bank.
- Verify: a real read query against the bank returns a result.
