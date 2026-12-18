# close-day

Evening routine. Run in Claude Code with the personal account, launched inside personal-brain (`/close-day`).

1. Read `CLAUDE.md`, including the Glossary.
2. Find daily notes to process: today's, plus any note from the last 7 days whose `## Done today` section is still empty.
3. Ask questions first, one at a time, in this order:
   1. **Untagged Log lines** that need a home: "Where does this belong?" Offer existing workstreams from the Glossary, "new workstream", "idea" or "just a log line". After he answers, append the tag to the end of that line and nothing else.
   2. **Unknown tags**: "Is #<tag> a new workstream, an idea or a one-off? What should it be called, and what's its goal in one line?" Only after a clear yes, create the page from the matching template and add a row to the Glossary.
   3. **Tasks added today with no due date**: ask for a due date, or leave it undated if he says so.
   4. **Tasks open for more than 7 days**: keep, reschedule or drop? Delete a task only after an explicit "drop".
   - If Prateek says "skip", or stops answering, append the remaining questions to `questions.md` with today's date and source link, then continue.
4. Fill `## Done today` in each processed note: list the tasks ticked that day (done date ✅ that day) and the Log lines tagged `#decision`. If there are none, write "Nothing logged as done." so the note counts as processed.
5. Don't update workstream pages; that is the weekly routine's job.
6. Summarise in three lines at most: questions answered, questions parked, pages created.
