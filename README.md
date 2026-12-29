# ValidEmail skills

Skills that teach AI coding assistants to use [ValidEmail](https://validemail.net), an email verification service. They work with Claude Code, Cursor and other assistants that read `SKILL.md` files.

```bash
npx skills add ReftechSoftware/validemail-skills
```

| Skill | What it does |
|---|---|
| [email-verification](skills/email-verification/SKILL.md) | Adds email checks to a sign-up form, or checks a whole list, in Node.js, Python, PHP, Ruby or plain HTTP |

Then ask your assistant something like "check email addresses on our sign-up form".

You need a ValidEmail API key in the `VALIDEMAIL_API_KEY` environment variable. New accounts get 10 free credits.

Questions? Write to info@validemail.net.

## License

MIT
