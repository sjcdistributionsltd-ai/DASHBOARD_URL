# Orbis home relay: MacBook script

Public copy of `scripts/droplet-cron/orbis-relay/mac-setup.sh` from the
workhive repo, so the spare MacBook at home can download it with one command.
It holds no passwords or keys: it makes its own key on the MacBook and prints
the public half for the droplet step. It also leaves out the droplet's
address, which you pass in when you run it.

On the MacBook (Terminal), with the droplet address from the workhive repo's
`scripts/droplet-cron/orbis-relay/README.md` in place of `DROPLET_ADDRESS`:

```
curl -fsSL https://raw.githubusercontent.com/sjcdistributionsltd-ai/DASHBOARD_URL/claude/workhive-sjc-app-dashboard-u6zqgw/orbis-relay/mac-setup.sh -o /tmp/mac-setup.sh && bash /tmp/mac-setup.sh DROPLET_ADDRESS
```

The full steps, the droplet side and the switch-back-on are in the workhive
repo: `scripts/droplet-cron/orbis-relay/README.md`.
