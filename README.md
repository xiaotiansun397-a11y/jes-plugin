# JES plugin for Codex

Make short product videos for Vietnamese sellers on [JES](https://jesvideos.com) from Codex, with your own JES points. Same prices as the JES website; Codex shows the price and asks before spending points.

| Plugin | Address |
| --- | --- |
| `jes` | `https://jesvideos.com/api/mcp` |

This is a remote connection: the plugin contains no credentials and runs no local server. You sign in with your own JES account.

## Install

```
codex plugin marketplace add https://github.com/xiaotiansun397-a11y/jes-plugin.git --ref main
codex plugin add jes@jes
```

Then start a new Codex task and authorize your JES account: choose how many points may be used per day and click "Allow" on the JES page.

## Update

```
codex plugin marketplace upgrade jes
codex plugin add jes@jes
```

## Disconnect

On JES, open Account and click "Disconnect" under "Connected AI assistants".

Help: https://jesvideos.com/ai-assistant

Before you sign in, `https://jesvideos.com/api/mcp` answers 401 and the two `/.well-known/oauth-*` documents answer 200. That is normal.
