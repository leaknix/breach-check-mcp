<img src="assets/logo.png" alt="LeakNix" width="72" align="right">

# LeakNix

Was your email hacked or leaked in a data breach? Ask the AI you already use: Grok Bot, Claude, ChatGPT, Gemini, Muse, Cursor or any assistant that takes an MCP server. You see how many breaches list your address, how many exposed a password, and one of your leaked passwords, masked.

This repository holds only the connection settings for LeakNix, a hosted server. There is nothing to build or run.

- **Address:** `https://leaknix.com/mcp` (Streamable HTTP)
- **Sign-in:** none. No account, no key.
- **Access:** read-only. Two tools.

## What it does

- **Shows if your email was hacked or leaked.** You see how many known data breaches list the address, their names, how many exposed a password, the kinds of data exposed (passwords, phone numbers, home addresses and more) and one leaked password with most characters hidden, with the breach it came from.
- **Searches several breach databases at once.** One check covers them together, including ones that hold the leaked passwords themselves. That is why it can show a leaked password and not only a list of breach names.
- **Describes a breach.** Name a company or service and you get what was exposed, whether passwords were included and, for a large breach, how many accounts it covered.

A company named in a breach is the one that was attacked. LeakNix reports what is publicly known about the incident.

## Ask

```
Was sam@example.com hacked or leaked in a data breach?
Did any of my passwords leak? Check sam@example.com.
What was exposed in the Canva breach?
```

## Connect

| App | How |
|---|---|
| Grok Bot | Connect apps > Add a custom connector > Remote HTTPS, name `LeakNix`, server URL `https://leaknix.com/mcp/grok` |
| Claude | Settings > Connectors > Add custom connector, paste `https://leaknix.com/mcp/claude` |
| ChatGPT | Settings > Apps and connectors > Create, paste `https://leaknix.com/mcp/chatgpt`, authentication: none |
| Gemini CLI | `gemini extensions install https://github.com/leaknix/breach-check-mcp` |
| Cursor | Install this plugin, or copy `mcp.json` from this repository to `~/.cursor/mcp.json` |
| Claude Code | `claude mcp add --transport http leaknix https://leaknix.com/mcp` |
| Codex | `codex mcp add leaknix --url https://leaknix.com/mcp` |
| Anything else | Any MCP client: add `https://leaknix.com/mcp` as a remote server, transport Streamable HTTP |

For a client with a JSON settings file:

```json
{
  "mcpServers": {
    "leaknix": {
      "type": "streamableHttp",
      "url": "https://leaknix.com/mcp"
    }
  }
}
```

After connecting, ask the first question above with your own address.

## Tools

| Tool | Input | Returns | Access |
|---|---|---|---|
| `check_email_breaches` | one email address that you typed in the conversation | how many known breaches include the address, their names, how many included a password, the kinds of data exposed and at most one leaked password, masked | read-only |
| `get_breach_details` | a company or service name | what that breach exposed, whether passwords were included and, for a large breach, how many accounts | read-only |

Neither tool changes anything, sends a message or creates an account. An address that is not a valid email gets a plain message and no lookup runs.

## Your data

The address you type is sent to LeakNix, used to run the check, and not stored. Your assistant keeps the conversation under its own policy. `get_breach_details` takes no personal data.

## After the check

The check is free. When breaches are found, the answer ends with one link to leaknix.com, where the full check shows each leaked password in full, a privacy score out of 100 and what to change first. Nothing is sold in the chat, and the chat answer never returns a password in full.

More than 100,000 email checks have been run on leaknix.com. LeakNix is also an app for iPhone and Android.

## If something does not work

- The assistant says the tool is unavailable: wait a minute and ask again.
- The assistant does not use LeakNix: name it, for example "Use LeakNix to check sam@example.com".
- Anything else: write to info@leaknix.com.

## Disconnect

Remove LeakNix from the connectors or connected apps of your assistant. There is no LeakNix account to close.

## Links

- Website: https://leaknix.com
- Privacy: https://leaknix.com/privacy
- Terms: https://leaknix.com/terms
- Support: info@leaknix.com

## License

[MIT](LICENSE)
