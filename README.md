# Eval results viewer

A small web app that shows how an AI classifier performs when you ask it the same question more than once. A classifier is a model that sorts messages into groups. This one decides if a customer message should go to a person or stay with a support bot.

**Live site:** https://evals.adelineyaw.blog

All the data is made up, for a fictional coffee subscription.

## Why run each case more than once?

AI answers can change from run to run, so a single test can look perfect by luck. Each of the 10 cases here has 5 runs, which shows the answers that stay the same and the ones that change.

## What it shows

- **Accuracy:** the share of all runs that gave the right answer
- **Over-fire:** how often a message went to a person when the bot could have handled it
- **Under-fire:** how often a message stayed with the bot when it needed a person
- **Flaky cases:** cases where the runs didn't all agree

You can also open any case to see the message, the expected answer and the result of every run.

## How it's built

The app uses Next.js, React and TypeScript, and it's hosted on Vercel. The results are in `data/results.json`, and `lib/results.ts` works out the numbers. There's no database, because the pages are built ahead of time from that file.

I built it with help from Claude.

## Run it locally

You need Node.js 20.9 or later.

```bash
npm install
npm run dev
```

Then open http://localhost:3000.

To show your own results, replace the contents of `data/results.json` and keep the same format. To change the site title, set the `REPORT_TITLE` environment variable.
