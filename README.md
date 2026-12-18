# UsagePossible

Know what your AI subscriptions and API accounts cost, and how close you are to their limits.
UsagePossible runs on a server or in a container, or as a desktop app for Windows and Linux, and
keeps your credentials on your own machine.

- Tracks spend and usage across AI subscriptions and API accounts in one place.
- Shows how much of each plan's limits you have used, and when they reset.
- Alerts you before a budget or a limit is reached, by email, webhook or your other channels.
- Keeps budgets, and reports spend and usage over time.
- Lets an AI agent read your usage over MCP, if you allow it.

## Download

Download the [latest release](https://github.com/DevPossible/UsagePossible/releases/latest).

| System | File |
| --- | --- |
| Windows 10 and 11, x64 | `UsagePossible-Windows-x64.msi` |
| Debian 13, Ubuntu 24.04 or newer | `UsagePossible-Debian-amd64.deb` |
| Fedora | `UsagePossible-Fedora-x86_64.rpm` |

Check a download against `SHA256SUMS`. The desktop app tells you when a newer version is out.

## Container

The [Docker Hub image](https://hub.docker.com/r/devpossible/usagepossible) runs on Linux amd64, and
is the main way to run UsagePossible: always on, it collects usage and sends alerts around the clock.
Replace `latest` below with a published version from its
[tags](https://hub.docker.com/r/devpossible/usagepossible/tags) to pin that release.

UsagePossible encrypts the credentials you save with a key you give the container as a secret, kept
apart from its data. Make it once and keep a copy in your password manager:

```sh
openssl rand -base64 32 > usagepossible.key
docker run -d --name usagepossible --restart unless-stopped \
  -p 127.0.0.1:8443:8443 -v usagepossible-data:/data \
  -v "$PWD/usagepossible.key:/run/secrets/usagepossible-key:ro" \
  -e USAGEP_KEY_FILE=/run/secrets/usagepossible-key \
  --cap-drop ALL --security-opt no-new-privileges \
  devpossible/usagepossible:latest
docker logs usagepossible
```

Open <https://localhost:8443>, accept the certificate the server made for itself, and enter the setup
code from the log. To update, pull the new image and replace the container with the same volume and
key. The [user guide](https://github.com/DevPossible/UsagePossible/wiki/Installing) has Docker
Desktop steps, a compose file and every setting.

## AI agents (MCP)

Agent access is off until you set it up in Settings, and can be read-only. Saved credentials are
never given to an agent.

- Desktop: Settings shows the configuration to add to your agent.
- Server: make a token in Settings and point the agent at `https://<server>:8443/mcp` with it as a
  bearer token.

## Free and licensed

The free edition is the whole product for one person: every provider, alerts, notification channels,
the dashboard, reports, the agent and MCP. It collects two accounts on a schedule, and everyone who
signs in is an admin. A license adds more collected accounts, budgets, and viewers who can see but
not change. See [Free and Licensed](https://github.com/DevPossible/UsagePossible/wiki/Free-and-Licensed).

Connect only accounts you own or are authorized to manage.

## Support

The [user guide](https://github.com/DevPossible/UsagePossible/wiki) covers every feature; the **?**
button in the app opens it. For anything else, email support@devpossible.com. Never send or post your
license key, passwords or API keys.

UsagePossible is proprietary software; see [LICENSE](LICENSE).
