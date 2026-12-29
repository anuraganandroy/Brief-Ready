# BriefReady
Turns a pasted project request into an editable brief: Confirmed, Unclear and Missing points, quoted evidence, checklist and client questions.

Team Apex: Anurag Anand Roy. 
HackTheFuture Hackathon, Round 2.

## The Documentation of BriefReady
| https://drive.google.com/file/d/1wS6a8pjooVW8DXCNrPlafe01MacwgF8V/view |

## How it works
- `index.html`: interface, quote check and keyword-based fallback
- `api/review.js`: Vercel function that calls the Gemini API
- Environment variables: `GEMINI_API_KEY`

The keyword fallback is limited (English and some Hinglish words). No database; the last review is kept in the browser's local storage.

## AI disclosure
AI tools (Claude and Gemini API) were used during development to support coding, problem-solving and documentation. The project structure, implementation, testing and final integration were handled as part of the team's development process.
