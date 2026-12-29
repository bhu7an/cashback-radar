# Cashback Radar

An AI workflow in n8n that finds why an ATM cashback offer is failing, and sends each problem to the team that can fix it.

![Scorecard from the first run](preview%20%281%29.webp)

## The problem

A cashback offer only works if every step happens: first transaction, offer shown, customer comes back, cashback paid. When fewer people use it, the total doesn't say which step broke. A sales rep might visit an ATM when the real problem is a broken screen or a failed payment.

## How it works

1. **Upload** a weekly CSV with numbers and a field note for each ATM.
2. **Find the break.** Plain maths checks each step of the cashback cycle.
3. **Ask Gemini.** The AI reads the numbers and the note (English, Hinglish or Kannada), picks a team and drafts a message.
4. **Safety checks.** Fixed rules can overrule the AI.
5. **Approve.** A person reads every message and picks which teams to alert.
6. **Route.** Sales gets a visit plan per rep, tech gets ranked tickets, payments gets failed cashbacks in rupees, and a manager gets the cases the AI wasn't sure about.

## Safety rules

- A message with a number that isn't in the ATM's data goes to a manager.
- If 10% or more of cashbacks fail, or a customer says they weren't paid, it goes to payments.
- If under 60% of customers saw the offer, tech checks it before sales visits.
- If the AI is unsure or fails, a person decides.

## Result

First run with Gemini, on 18 made-up cases:

| Test | AI alone | With safety rules |
| --- | --- | --- |
| Sent to the right team | 17 / 18 | 18 / 18 |
| Missed money problems | 1 | 0 |
| Found the right cause | 17 / 18 | Same |

![Scorecard from the first run](preview(1).webp)

**The miss:** a customer said their cashback never arrived, but only 1 of 120 had failed that week, so the AI said to leave it. A rule caught the complaint and sent it to payments.

In a later run the AI step failed completely. Clear cases still reached tech and payments, and unclear ones went to a manager.

## Limits

- All ATMs and numbers are made up.
- The cases, expected answers and rules were written together, so this is an easy test. Next step: harder cases written separately.
- Alerts go to one email address for the demo.

## Run it

1. In n8n, import `cashback_radar_workflow.json`.
2. In **Ask Gemini**, create a Header Auth credential. Name: `x-goog-api-key`. Value: your Gemini API key.
3. In the four **Email** boxes, choose your Gmail account.
4. Execute the workflow and upload `sample_atms.csv`.

Never put your API key in this repo.

## Files

- `cashback_radar_workflow.json`: the n8n workflow
- `sample_atms.csv`: made-up data for 24 ATMs
- `results_run_1.html`: the results page from the first run. Download it and open it in a browser.

Made by Bhuvan S Hiregoudar, with help from Claude.
