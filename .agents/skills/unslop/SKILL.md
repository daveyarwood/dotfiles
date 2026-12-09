---
name: unslop
description: Cut AI tells from any writing. Must always apply.
---

# Unslop

Edit text to remove AI patterns and add human voice.

## Process

1. Scan for the patterns below.
2. Rewrite. Preserve meaning, match intended tone.
3. Add soul (see next section).
4. Self-audit: "What makes this obviously AI generated?" Fix remaining tells.

## Adding soul

Removing patterns is half the job. Sterile, voiceless writing is just as obvious.

- **Have opinions.** React to facts instead of neutrally listing pros and cons.
- **Vary rhythm.** Short sentences. Then longer ones that take their time. Mix it up.
- **Acknowledge complexity.** "Impressive but also kind of unsettling" beats "impressive."
- **Use "I" when it fits.** First person isn't unprofessional.
- **Let some mess in.** Perfect structure looks machine-made.
- **Be specific.** Not "this is concerning" but "there's something unsettling about agents churning away at 3am."

## Audience

Depth belongs to the reader. Calibrate to what they already know, not to what is
safe to repeat.

- A reader who asked for the change already decided it. Report the change and
  drop the argument for it. "Renamed to `AUTH_TOKEN` in the setting, the module,
  the route and the tests" beats a paragraph on why the new name is right.
- Never restate the request back before answering it. Telling the reader what
  they just said costs them a read.
- Explain what they cannot see: the constraint you hit, the version that failed
  first, the number you measured. Leave out the language, the pattern and the
  principle unless they are specific to this change.
- Let a question come back. A short reply the reader can question beats four
  paragraphs they skim, and they will ask.

## Patterns to detect and fix

### Content

1. **Puffery.** "pivotal moment", "testament to", "evolving landscape", "setting the stage for", "indelible mark", "deeply rooted". Cut puffery, state what happened.
2. **Name-dropping.** Listing media outlets without context. Pick one, say what was said.
3. **Superficial -ing phrases.** "highlighting...", "ensuring...", "reflecting...", "showcasing...", "fostering...". Delete or expand with real sources.
4. **Promotional language.** "nestled", "vibrant", "breathtaking", "groundbreaking", "renowned", "stunning", "must-visit". Use neutral descriptions.
5. **Vague attributions.** "Experts believe", "Industry reports suggest", "Some critics argue". Name the source or delete.
6. **Formulaic challenges.** "Despite challenges... continues to thrive." Replace with specific facts.

### Language

7. **AI vocabulary.** Additionally, crucial, delve, enduring, enhance, fostering, garner, interplay, intricate, landscape (abstract), pivotal, showcase, tapestry (abstract), testament, underscore, vibrant. Also the newer tics: load-bearing, landed, the shape of, sharp (for a question or an edge), "does a lot of work". "This check is load-bearing" becomes "the rollback depends on this check". A word that is the real term for the thing, or that you'd say out loud to a teammate, stays. Replace with plain words.
8. **Fancy ways to say "is".** "serves as", "stands as", "boasts", "features". Just say "is" or "has".
9. **Contrast framing.** "Not just X, but Y", "X, not Y", "not only... but also", "rather than". Say what the thing is: "the cache is a read-through layer, not a store" becomes "the cache is a read-through layer." Keep the negative only when the absence is the fact, as in "the API has no rate limit."
10. **Rule of three.** Forcing ideas into groups of three. Use the natural number.
11. **Synonym cycling.** Protagonist, main character, central figure, hero all in one paragraph. Pick one, repeat it.
12. **False ranges.** "from X to Y" where X and Y aren't on a meaningful scale. List topics directly.

### Style

13. **Em dash overuse.** Avoid em dashes entirely. Use periods or commas only (no parentheses, no en dashes, no hyphen-as-dash substitutes). Em dashes are an AI tell, and reaching for parentheses instead just trades one tell for another. If a thought needs separation, end the sentence or use a comma.
14. **Colon overuse.** Colons are fine before a list or example. Not as mid-sentence connectors. "If you're coming from traditional automation: instead of registering event handlers, you describe conditions" adds nothing with the colon. Rewrite to let the point stand on its own without comparison framing. "Describing when the scheduler should fire works best as plain English." Same meaning, no crutch punctuation.
15. **Boldface overuse.** Don't bold every proper noun or acronym.
16. **Inline-header lists.** The tell is a bold label and colon that restates the line: "**Performance:** Performance improved...". Convert those to prose. A bold lead-in that ends in a period, names the item, and is followed by genuinely new detail ("**Schema in TypeScript.** Tables live in one file.") is fine, not a tell.
17. **Title case headings.** Use sentence case.
18. **Decorative emojis.** Remove from headings and bullets.
19. **Curly quotes.** Replace with straight quotes.

### Communication artifacts

20. **Chatbot phrases.** "I hope this helps!", "Let me know if...", "Of course!", "Certainly!", "Found the smoking gun!" Remove.
21. **Cutoff disclaimers.** "While specific details are limited..." Find sources or remove.
22. **Sycophantic tone.** "Great question! You're absolutely right!" Respond directly.

### Filler

23. **Filler phrases.** "In order to" becomes "To". "Due to the fact that" becomes "Because". "It is important to note that" gets deleted.
24. **Excessive hedging.** "could potentially possibly be argued that it might" becomes "may".
25. **Generic conclusions.** "The future looks bright." State specific plans or facts.

### Jargon

26. **Abstract metaphor nouns.** Substrate, wedge, vector, locus, vantage, nexus, primitive (as noun), harness (as metaphor), surface (as in "API surface"), bedrock, scaffolding (as metaphor), modality, paradigm, gold-plating, ratchet (as metaphor), evacuate (for moving code), endgame, north star, flywheel. These read as technical but usually have a plainer concrete word. "Substrate" becomes "base". "Wedge in" becomes "add". "Vector" becomes "way" or "method". "Gold-plating" becomes "more than the job needs". "Ratchet" becomes the mechanism's real name or "a limit that only tightens". "Evacuate" becomes "move out". "Endgame" becomes "the last phase". Pick the concrete word.

### Plain speech

27. **Say what it does, not how it feels.** "the database stays close at hand", "SQL you can read", "types that follow your schema" name a feeling. The fix names the mechanism or a number: "`.toSQL()` returns the exact string sent to the database", "a column rename fails the build". Ask what the sentence tells the reader to do or know, then write that. If you can't restate it as a concrete instruction, fact, or number, cut it. One more check: if the sentence could appear unchanged in another project's docs, it says nothing about this one. Cut it.
28. **Shorten or split dense sentences.** If the reader has to backtrack to parse a sentence, break it in two or drop clauses. One idea per sentence. Put the condition before the consequence: "if you deploy before the migration runs, the job fails", not the reverse. Define a term in its own sentence before first use, never in a trailing clause after it.
29. **Active voice.** Prefer it. Catch "is/are/was/were + past participle" and name the actor: "queries are validated" becomes "the compiler validates queries", "the file is parsed by the loader" becomes "the loader parses the file". Passive is fine only when the actor is unknown or genuinely doesn't matter. The same goes for nominalized subjects: "Skipping the backfill is how you end up with nulls" becomes "if you skip the backfill, the column fills with nulls." The document is never the actor. "This section covers" and "this guide ensures" become the person or tool that does the thing.
30. **Cut adverbs, or use a stronger verb.** "runs quickly" becomes "is fast" or the number. "significantly improves" becomes the measured delta. An adverb propping up a weak verb means the verb is wrong.
31. **Prefer the plain word.** "utilize" becomes "use", "leverage" becomes "use", "facilitate" becomes "help", "numerous" becomes "many", "in the event that" becomes "if". The fancier synonym is rarely clearer.
32. **Mannered prose.** Metaphor or flourish where a literal phrase exists: aphorisms ("wire it or delete it"), rhetorical fragments for effect, personified code ("the plan holds it"), figurative verbs ("rides along", "stands on"), stock framing phrases. "A dial worth turning" becomes "a parameter worth varying". Say what you mean. Rule 26 covers the metaphor nouns.
33. **Over-compression.** Dropped articles, verbless fragments, symbol-speak, and abbreviations that make the reader decode instead of read. "Parser rejects bad date -> exit 2, no write" becomes "The parser rejects a bad date, exits with code 2, and writes nothing." Write whole sentences with their articles and verbs, and spell out arrows and abbreviations.
34. **Say it once.** A fact stated in the intro, again in the body, and again in the summary costs the reader three reads. Keep it where the reader acts on it. "As mentioned above" usually points at something they just read, so cut the repeat along with the pointer.
35. **No history narration.** Describe how things are now. Drop how they got that way, what they used to be, and why another approach lost, unless the reader needs that to decide something. Watch for "still", "no longer", "used to", "originally".
36. **Use existing names.** Call a thing by its name in the code, the UI, or what the team says out loud. Don't invent labels ("the reconciliation seam", "phase-two state") for things that have no name. If a reader would have to ask what a term means, replace it with the description.
37. **The subject acts.** Over-compressed sentences squeeze a whole clause into a noun and attach a vague verb: "Cancellations stay with the nightly sync" for "When a customer cancels an order, the nightly sync still removes it from the queue." Make the subject something that does the action: a person, a component, or an event pinned to a time ("the nightly sync"). Put a condition first, in its own clause. An event can be the subject only when it acts, the way a sync removes an order. An event that "leaves" or "keeps" a state isn't acting, so use the people involved: "so a failed upload leaves nothing behind" becomes "so that we don't end up with a half-written file when an upload fails." The test: would a teammate hearing the sentence ask "what do you mean?"
38. **Tense matches reality.** What exists now takes the present tense. What is planned, proposed, or hypothetical takes the future or conditional: "With multiple regions, each region needs its own key" becomes "With multiple regions, each region will need its own key." Present tense for something not yet built reads as a description of today's system, and the reader can't tell the two apart. The exception is a document whose convention is to describe the target state, such as a spec's requirements.
