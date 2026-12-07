# AI tools used

Required by the Tatweer Hackathon: a list of the AI tools we used and what for.

> Team: update this list so it's complete and accurate before the final submission. Add any other tools you used and what for.

## Tools used to build the project

| Tool | Used for |
| --- | --- |
| Claude (Anthropic) | Researching the problem and existing solutions, planning, drafting code for the website and Apps Script backend, drafting the directory keywords and documentation |
| [Add tool] | [What for] |

## AI inside the product

Ask Liwa uses the **Google Gemini API** to understand visitor questions in Arabic and English and pick matching businesses.

How we keep it honest and safe:
- **It can only use our directory.** The AI is instructed to answer only from the businesses in our Google Sheet and never invent places, phone numbers or hours.
- **The backend double-checks.** Any business ID the AI returns that isn't in the directory is thrown away.
- **It admits when it doesn't know.** Unanswered questions are logged for the Opportunity Board instead of guessed.
- **Fallback without AI.** If the AI is unavailable or the daily limit is reached, Ask Liwa uses keyword search of the directory.
- **No personal data.** Visitors don't sign up. Only the question text, time and button taps are stored.
- **Cost limit.** A daily cap on AI calls prevents unexpected costs.

## How we used AI responsibly

- Every fact in our documents links to its source, which we checked.
- All code was reviewed, tested and committed by registered team members.
- Business listings are real public information or clearly labelled demo data.
