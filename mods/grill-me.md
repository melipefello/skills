# grill-me

Upstream: mattpocock/skills:skills/productivity/grill-me and mattpocock/skills:skills/productivity/grilling (pins in manifest.json)

## Grilling inlined
- Original: grill-me is a user-only wrapper whose body calls the Skill tool with "grilling"; grilling holds the instructions.
- Mine: one skill. grilling's body under the name grill-me.
- Why: the forwarding adds a hop and a second skill to keep in sync, with no gain; grill-with-docs, the other caller, is replaced by "The glossary joins the grill".

## The glossary joins the grill
- Original: grilling knows no glossary; `grill-with-docs` is a second command that calls "grilling" and "domain-modeling".
- Mine: when the project keeps a `GLOSSARY.md`, grill-me calls the `glossary` skill before the first round: its terms open the settled vocabulary, a thing with no term gets a naming question, and the closing summary lists the session's new terms, written once the user confirms them.
- Why: one command to remember; upstream's docs page reports that models load grilling and skip domain-modeling, so the call sits on a checkable condition. The terms wait for the end so a dropped design leaves none behind.

## Model-invoked, with grilling's description
- Original: grill-me is user-only (`disable-model-invocation: true`) with a human-facing description; grilling is model-invoked on "grill" phrases.
- Mine: grill-me takes grilling's description and is model-invoked.
- Why: other skills (run-tickets) offer "/grill-me" and need the model to reach it; the separate grilling install is dropped, so the always-loaded cost stays the same.

## Codex metadata removed
- Original: both skills ship `agents/openai.yaml` for OpenAI Codex.
- Mine: removed.
- Why: only Claude Code is used. Moves away from the tested original: Codex loses the skill's metadata.

## Round size capped at three
- Original: each round asks the whole frontier.
- Mine: at most three frontier questions per round, the ones that unblock the most first.
- Why: answer quality drops with many questions in one go. The cap was five until 2026-12-23; the user's writing style allows three questions in a reply, and the two rules disagreed. The total number of questions stays open; only the round count grows.

## Questions an answer could make moot wait
- Original: only a question whose answer depends on another open question waits for a later round.
- Mine: a question that another answer in the same round could make moot also waits.
- Why: a discard answer early in a round made later questions in that round irrelevant after they had been answered. Upstream docs name this as a known, unguarded limit.

## A question left out takes the recommended answer
- Original: no rule for a question the user leaves unanswered.
- Mine: a question the user's reply leaves out takes the recommended answer and counts as answered, for the frontier and for the closing summary. The next round opens with one line that names each answer taken this way, by its question number and in a few words, so the user can reopen one by its number; after the last round, that line sits above the closing summary. The round format shows the line.
- Why: with no rule, a question the user skipped was never asked again, and its topic reached the spec only through the agent's closing summary; the opening line keeps each such answer in view. The version before this one carried every unanswered question into the next round, and the user kept typing "as recommended": the questions/defaults split of 2026-11-11 did not lower the rate (49 of 262 typed prompts before it, 26 of 142 after). The user, 2026-11-13: "Other than that, if I don't say something about an answer, we go with the recommended option".

## Real options on lettered lines
- Original: every question is worded so "yes" accepts the recommendation.
- Mine: a question with real options lists them on lettered lines, each with what the user gets, with the pick named on the ➡️ line; "yes" takes the pick, a letter takes another. Every other question stays yes/no.
- Why: the user, 2026-11-13: "I think with the latest version of /grill-me it has stopped giving 'different options', and it now suggests only one option to see if I agree or not. I miss being able to look at different options and choose. Can we keep both behaviours?" A blind three-version test that day showed this version asks with letters where upstream asks one yes/no proposal; the user picked it on 2026-11-14 ("Fix 10").

## Questions descend from role to content, in settled vocabulary
- Original: no rule on the level of a question or on the words it uses.
- Mine: settle what a part of the design is for before asking what fills it, keep each recommendation at the level of its question, and use only agreed nouns plus terms the question itself defines.
- Why: questions jumped to concrete content before the role of that part was settled, and used nouns the user had not agreed on; the user corrected this three times in one session, and each correction cost a round.

## Outputs are question rounds and one summary; spec and tickets belong to their skills
- Original: ends with a prohibition, "Do not act on it until the user confirms you have reached a shared understanding."
- Mine: the design tree holds what the product does and why; the spec's shape belongs to `/to-spec` and the ticket count, order and sizing to `/to-tickets`, both invoked by the user. The only outputs are question rounds, the mockup (see "A mockup before the detailed questions") and one closing summary, which writes nothing and whose last line offers the next step: build it now when one agent can build it in one go, `/to-spec` for larger work.
- Why: with the prohibition, Codex wrote four coach files mid-interview and they had to be reverted (FPractice retro, 2026-10-12). Later, "files, code and plans come after that confirmation" invited the grill to plan the spec, the tickets and the feedback file: the user restated the boundary in seven FGame sessions, and one grill absorbed a `/to-spec`. The closing line named only `/to-spec` until the user refused it in five of five small projects ("Build it!", "Implement it now.", "I'll skip the spec, let's build it directly.").

## Summary holds only answered and settled decisions
- Original: no closing summary is named.
- Mine: the closing summary holds only answered decisions and settled defaults; a topic never put in a round goes into one first.
- Why: topics never asked about appeared in the agent's closing summary as if settled; the user pasted the summary back, and the spec then treated them as decisions.

## Questions and defaults
- Original: every frontier decision is asked; the session is done when every branch is visited, nothing left silently assumed.
- Mine: the frontier splits into questions and defaults. A question is a decision where the user holds information the agent lacks, or could plausibly choose differently from the recommendation; the first question is how the user will use the thing. Every other decision is a default, listed once, after the questions of the round where it enters the frontier, as one plain numbered sentence holding the decision and its reason. The user reopens a default by its number; an untouched one is settled. Done when every branch is answered or settled as a default.
- Why: in FGame 19 of 31 grill rounds were "go with recommendations"; about 90% of 124 recommendations went through unchanged, and the content-level ones were reversed 36 hours later with four of eleven tickets. The user: "I'll only be able to tell if I like them after I test it out." The first split (goal or taste, or costs more than a ticket to reverse) still drew about 65 answers of the form "Other than what I've mentioned, go with the recommendations you had" across 12 sessions, and the user asked to "repeat the defaults with an easier sentence". Prototypes were built in one round before anyone asked how the user works with the thing ("I think you need to dig for the answers with me").

## A mockup before the detailed questions
- Original: no mockup step; only upstream's docs page sends a question talking cannot settle to the prototype skill.
- Mine: when the work has a screen, once the user has said how they will use it, the grill calls `prototype` for a rough mockup and asks the next round after the user has seen it.
- Why: a 3-hour interview settled a read-only dashboard; the first mockup showed in 3 minutes that the user wanted a control room. The user: "It's hard for me to reply to text, I can give feedback after I see the results".

## The feedback file's Open section comes first
- Original: no input besides the conversation.
- Mine: when the project keeps `.scratch/<feature>/feedback.md` (laid out by `/to-spec`), its Open section is read first.
- Why: seven of nine FGame grills began with the user typing "Read feedback.md".

## Web research is a fact lookup
- Original: facts from "the environment (filesystem, tools, etc.)" go to a sub-agent with a fresh context window.
- Mine: names the web (a fee, a policy, a version) as part of the environment.
- Why: the same session fetched five Steam docs inline during a round; the skill already routes facts to a sub-agent, it just did not say the web counts.
