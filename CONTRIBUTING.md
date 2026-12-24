# Contributing

Thanks for helping. This is a small tool, so small pull requests are the easiest to review.

## Set up

Fork the repository, then:

```bash
git clone https://github.com/<your-username>/django-csv-preflight.git
cd django-csv-preflight
python3 -m unittest discover -s tests -v
```

You need Python 3.10 or newer. The command-line tool has no dependencies. To work on the Django command, install Django in a virtual environment:

```bash
python -m pip install -e ".[django]"
```

## Pick an issue

1. Comment on the issue you want and wait until it is assigned to you.
2. Take one issue at a time.
3. If there is no update for 7 days, the issue goes back to the list.

## Pull requests

- Link the issue.
- Add a test for every change in behavior.
- Keep the command-line tool free of dependencies.
- The tool only reads files. It must never change the CSV or write to a database.
- Use made-up data in tests and examples. Never add real student or customer records.
