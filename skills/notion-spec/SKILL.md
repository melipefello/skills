---
name: notion-spec
description: Write a feature spec with the user through an interview, publish it as a short Notion page, and leave a state note a new chat can resume from.
argument-hint: "<feature name> [brief] | <feature> <change>"
disable-model-invocation: true
---

A **spec** says WHAT the player gets, never HOW it is built. Its readers hate to read but love to understand: every line on the page earns its place.

## 1. Project note

Find the project's notes folder and its `notion-spec.md` note through the project's memory index, and read the note: where pages go, title format, Notion quirks, who owns what. Without one, ask the user for the parent page and the team, and offer to save the answers as that note.

When `<notes folder>/features/<feature>.md` exists, this is a **resume**: read it, fetch its page, apply the change the user asks with step 3's update rules, then go to step 4. Interview again only for a change that reopens a decision.

Done when you know the parent page, the title format and the owners.

## 2. Interview

Call the Skill tool with "grill-me", passing the user's brief. Hold these conventions through every round:

- **Options carry numbers.** Each option of a question gives one concrete example in plain words with numbers ("A. Luck decides: the player wins [7] duels in 10"). When the user finds a question confusing, rewrite it shorter with a simpler example.
- **Pending, not blocking.** A gap the user cannot close now becomes a Pending item with an owner, and the interview moves on.
- **Real decisions are questions.** A default the user could plausibly choose differently is asked, never settled silently.
- **Cheap alternatives.** When something described is expensive or missing, offer a cheaper version with the same feel.
- **Small blast radius.** The feature reuses existing systems as they are, lives in its own A/B test, and one remote switch turns it off.
- **Real owners.** Every owner is a named team member from the project note or the user; a role nobody on the team holds is never an owner.

When the user asks for a page early, create it at once as `WIP - <title>` and keep interviewing.

Done when grill-me has no open question left, or the user says done.

## 3. Page

Create or update the page where the project note says. Shape, top to bottom:

1. **Pending** box (yellow callout): one line per open item, each with its owner. Omit the box when nothing is open.
2. **One-line summary.**
3. **Why:** two or three sentences.
4. Only the sections this feature needs: player flow or what the player sees as short bullets, rules, what does not change, a settings table, release line, out of scope.
5. **Changelog** at the bottom: one dated bullet per change.

Every configurable value sits in [brackets], including undecided ones as a bracketed placeholder. People are plain-text names. Leave out implementation, analysis plans, background essays, and any decision that belongs to an owner other than the user. The page fits about one screen.

Later updates change only the lines the new information touches, add one dated changelog bullet, and move closed items out of Pending. Remove `WIP - ` from the title when the interview ends.

Done when a `notion-fetch` read-back shows every interview decision on the page, every tunable number in brackets, and every open item in Pending with an owner.

## 4. State note

Write or update `<notes folder>/features/<feature>.md`, about 10 lines:

```
# <feature>
verified <today>
- Notion: <title>, <url>, page id <id>
- Branch: <branch or none> | PR: <link or none>
- Decisions: <one line each, the few a new reader needs>
- Pending: <item, owner>
- Next: <the next step>
```

Then tell the user, in one line, that a new chat continues this feature from that path.

Done when the file holds the current page id, branch, PR and pending items, and the user has its path.
