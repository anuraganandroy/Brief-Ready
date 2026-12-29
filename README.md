# BriefReady
Turns a pasted project request into an editable brief: Confirmed, Unclear and Missing points, quoted evidence, checklist and client questions.

Team Apex: Anurag Anand Roy. HackTheFuture Hackathon, Round 2.

## How it works
- `index.html`: interface, quote check and keyword-based fallback
- `api/review.js`: Vercel function that calls the Gemini API
- Environment variables: `GEMINI_API_KEY`, optional `GEMINI_MODEL`

The keyword fallback is limited (English and some Hinglish words). No database; the last review is kept in the browser's local storage.

## AI disclosure
An AI assistant (Claude) generated the code and helped draft the documents. The app uses the Gemini API.
