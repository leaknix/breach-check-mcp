# LeakNix for Claude

LeakNix is a data breach check for your email. Type your own email address in the conversation and Claude checks it against several breach databases together.

Connector URL: `https://leaknix.com/mcp/claude` (Settings > Connectors > Add custom connector). No account, sign-in or key.

## What you get

- how many known data breaches list your email, and their names
- how many of those breaches included passwords
- the kinds of data exposed, such as phone numbers or home addresses

It gives totals and names, not which breach exposed what, and no dates. On this connector it never shows a password.

Being listed means your email was leaked in a known data breach, not proof that your mailbox was hacked.

You can also ask about one publicly known breach by company name, such as Canva. This breach lookup returns the kinds of data exposed, whether passwords were included and, for a large breach, how many accounts it covered. It takes no personal data.

When breaches are found, the answer ends with one link to leaknix.com. The detailed report there is paid. When none are found, it points to the LeakNix app for iPhone and Android for monitoring new breaches.

## Tools

| Tool | Takes | Returns | Access |
|---|---|---|---|
| `check_email_breaches` | one email address that you typed in the conversation | how many known breaches list the address, their names, how many included a password and the kinds of data exposed; never a password | read-only |
| `get_breach_details` | a company or service name | what that breach exposed, whether passwords were included and, for a large breach, how many accounts | read-only |

## Example prompts

1. Was my email hacked? Check my address name@example.com for data breaches.
2. Has my email name@example.com been leaked in any known data breach?
3. What kinds of my data were exposed in breaches that list my email name@example.com?
4. What was exposed in the Canva breach?

## Privacy and support

Your address is used to run the check and is not stored. Privacy policy: https://leaknix.com/privacy. Support: info@leaknix.com.
