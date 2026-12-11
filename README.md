# AI Lead-Qualification Workflow (Make.com + LLM)

A small-business automation that reads incoming website enquiries, scores how promising each one is with a large language model (LLM), logs the result to Google Sheets and notifies a person by email. It removes manual data entry and helps the right person see the best enquiries first.

> This is a working demo built and tested with made-up enquiries on free tiers.
>
> **No real client data is in this repository.** All examples, screenshots and test enquiries are synthetic. API keys, webhook URLs and connection details are not published.

## The problem

Small businesses often receive enquiries through a website form and handle them by hand: someone reads each message, copies the details into a spreadsheet, decides which ones matter and tells the team. This is slow, easy to forget and inconsistent. Good leads can wait behind low-value messages.

## What it does

1. Captures each new website enquiry automatically.
2. Sends the enquiry text to Google's Gemini model with clear instructions, and asks for a lead score plus a one-line reason.
3. Logs the enquiry, score and reason as a new row in Google Sheets.
4. Sends an email notification to the right person with the key details.

The result: no copying and pasting, a consistent first-pass sort, and a clear record of every enquiry.

## Flow diagram

```mermaid
flowchart LR
    A[Website enquiry] --> B[Make.com scenario starts]
    B --> C[LLM scores intent and gives a short reason]
    C --> D[New row in Google Sheets]
    D --> E[Email notification to a person]
    E --> F[Person reviews and follows up]
```

## Tools used

- **Make.com** (free plan) for the automation scenario, started by a custom webhook
- **Google Gemini** (a Flash-Lite model on the free tier, through Google AI Studio), called from Make.com's HTTP module for scoring and the one-line reason
- **Google Sheets** as the enquiry log
- **Email** module for the notification, sent to a person only

## Example (synthetic)

**Input enquiry**

> Hi, I need a five-page website for my plumbing business in Auckland. Budget is around $3,000 and I would like to start next month.

**Example output logged**

| Field | Value |
|---|---|
| Score | High |
| Reason | Clear need, stated budget and a near-term start date |
| Status | New, awaiting follow-up |

The exact score scale and columns can be adjusted to suit each business.

## Testing

Before using a workflow with real enquiries, I test it with made-up messages that cover different situations. Each test checks three things: the row is logged correctly, the score and reason make sense, and the email arrives with the right details.

| Test message | What should happen |
|---|---|
| Clear request with budget and timeline | High score, sensible reason |
| Vague message ("how much?") | Lower score, reason notes missing detail |
| Off-topic or spam-style message | Low score, flagged as not relevant |
| Very short or empty message | Handled without breaking the scenario |
| Message with unusual characters or very long text | Logged correctly, no failure |

I also check that failed runs are visible in Make.com so a broken step does not go unnoticed.

## Where a human stays in control

- The score is **guidance, not a decision.** The email goes to a person, not to the enquirer.
- Nothing is sent to the customer automatically.
- Every enquiry is recorded in the sheet, so a person can compare the score with the original message.
- A good habit is to spot-check a sample of scored rows each week and adjust the instructions if the scores drift.

## Data handling

- Only the information needed to follow up an enquiry is stored.
- Real enquiries contain personal information, so a live version should follow the NZ Privacy Act 2020: limited access to the sheet, clear purpose, and no sensitive data sent to AI tools that have not been approved.
- Keys, tokens and webhook URLs are never committed to this repository.

## Limitations and next steps

- Scores depend on the quality of the instructions given to the LLM and should be reviewed regularly.
- Next steps: add a confidence check that routes unclear enquiries to a person, add automatic follow-up templates for approval, and track how often high scores turn into real customers.

## Author

Apsana Khan, Auckland, New Zealand
GitHub: [github.com/afsanakh01](https://github.com/afsanakh01)
