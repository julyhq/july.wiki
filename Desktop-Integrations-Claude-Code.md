# Claude Code

Use July as the backend for [Claude Code](https://docs.claude.com/en/docs/claude-code). July runs the local API server and points Claude Code at it, so Claude Code's requests go to the models you choose in July instead of to Anthropic's cloud models. July does not install Claude Code.

Claude Code has three model tiers. You assign a July model to each:

- **Large Model** (Opus)
- **Medium Model** (Sonnet)
- **Small Model** (Haiku)

## Set up

1. Open **Settings** > **Integrations** > **Claude Code**.
2. For each tier, choose a model from the dropdown. It lists the models you have installed in July.
3. Click **Save & Enable**.

If the [Local API Server](Desktop-Api-Server) is stopped, July starts it first ("Preparing server for Claude Code"). It then saves the Claude Code settings and shows "Environment variables updated. Please try relaunching Claude Code in a new terminal window."

Open a new terminal and start Claude Code there.

## What Save & Enable changes on your computer

July writes environment variables that Claude Code reads, into your shell's profile file (on Windows, into your user environment). They are:

| Variable | Value |
|---|---|
| `ANTHROPIC_BASE_URL` | The address of July's local API server |
| `ANTHROPIC_AUTH_TOKEN` | The server's API key |
| `ANTHROPIC_DEFAULT_OPUS_MODEL` | Your Large Model |
| `ANTHROPIC_DEFAULT_SONNET_MODEL` | Your Medium Model |
| `ANTHROPIC_DEFAULT_HAIKU_MODEL` | Your Small Model |

Because these are written to a profile file, they apply to every Claude Code session you start from that shell until you remove them. **Reset** clears the saved settings and the environment variables.

## Extra environment variables

**+ Environment Variables** adds your own variables to the same set.
