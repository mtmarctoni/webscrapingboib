# BOIB reader

The BOIB is the official bulletin of the Balearic Islands. The government of the
islands publishes its laws, subsidies and decisions there. Each issue has dozens
of documents, and most of them do not matter to you.

This tool reads each new issue and emails you only the documents that match your
keywords, for example new subsidies for solar energy. It also warns you when the
name of a customer is in one of them.

![On the left, a page of issue 167 of the bulletin. On the right, the email: a short list of the documents that match, each with a link to the PDF and to the web page.](docs/email.webp)

## How it works

1. **It finds new issues.** It reads the RSS feed of the bulletin and remembers
   the issues it has already read. After a break of a few days, it reads all the
   issues it missed, the oldest first.
2. **It checks every document.** It compares each title with your keywords.
   Capital letters and accents do not matter: `energia` also finds "Energía".
3. **It looks for customers.** It searches the tables of the matching documents
   for the names on your list, such as a table of approved subsidies.
4. **It sends one email.** The email has a link to each document, the PDF files,
   and a warning at the top when it found a customer.

## Try it

You need Node.js 22.13 or newer and pnpm 11.

```bash
pnpm install
cp .env.template .env   # then fill in the settings below
pnpm start
```

Email is off at first. The tool then says how many documents match, and saves
their PDF files in `BOIBpdfs/`. So you can try your keywords before anybody gets
an email.

`pnpm start` reads the bulletin once and stops. Start it from a scheduler, such as
cron, to get an email for each new issue. `pnpm try` forgets what was read and
starts again with the latest issue.

## Settings

| Variable                     | Needed | What it does                                                                                             |
| ---------------------------- | ------ | -------------------------------------------------------------------------------------------------------- |
| `WORDSTOSEARCH`              | yes    | Keywords, separated by commas. One is enough for a match. Put `+` before words that must all be there      |
| `ZOHO_USER`, `ZOHO_PASSWORD` | yes    | The Zoho mailbox that sends the email. While email is off, any value works                                |
| `SEND_EMAIL`                 | no     | `true` sends the email. The default is `false`                                                           |
| `RECIPIENTS`                 | no     | The addresses that get the email, separated by commas                                                    |
| `CUSTOMERS`                  | no     | The names to look for, separated by commas                                                               |
| `NOTIFY_NO_MATCH`            | no     | `true` also sends a short email when there is no new issue                                                |

## How it is built

Node.js, TypeScript, Cheerio, Axios and Nodemailer, with tests in Vitest.

- **The rules stand alone.** The code that reads the pages and compares the words
  uses no network, no files and no email. So it is easy to test.
- **It opens only the official website.** It saves a file only when it is a real
  PDF of at most 50 MB, and only inside its own folder.
- **Every pull request is checked:** types, style, tests, build, unused code,
  secrets, and packages with known security problems.

## Documentation

- [ARCHITECTURE.md](ARCHITECTURE.md): the layers, the way of the data, and why it
  is built like this
- [CONTRIBUTING.md](CONTRIBUTING.md): commands, tests and conventions
- [SECURITY.md](SECURITY.md): what can go wrong, and what to check before you run it

## License

[MIT](LICENSE.md)
