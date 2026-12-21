---
name: "skill-updater"
description: "Update an existing skill by merging new information or requested changes into its current structure, without duplicates or extras. Use whenever the user wants to add to, change, correct or fix a skill that already exists, or says \"add this to my skill\". Not for creating a new skill."
---

# Skill Updater

Update a skill that already exists. Treat every update as a merge, not an append: when it's done, the skill should read as if the new information had been there from the start.

If the skill doesn't exist yet, use `skill-creator` instead.

## 1. Read the whole skill

Read the current `SKILL.md` and every text file it bundles (references, scripts, agents) before changing anything. You can't spot a duplicate or pick the right section in a file you haven't read. Read the saved version, not an earlier draft from the conversation.

Note how it is organized: what each section and file covers, and its tone, formatting and level of detail.

If it's unclear which skill the user means, ask.

## 2. Split the request into single facts

Break what the user gave you into separate facts, rules or changes. One paragraph often holds several that belong in different places.

## 3. Give each fact one outcome

Compare by meaning, not wording, and search the whole skill, not only the obvious section.

| The fact... | Do this |
|---|---|
| Is already covered, even in other words | Ignore it |
| Adds detail to something covered | Complete that passage where it stands |
| Contradicts something in the skill | Replace the old version everywhere it appears |
| Is new | Place it in the section or file that covers its topic |
| Is an explicit request to change or remove something | Do exactly that |

If you can't tell whether the user meant to override the existing content, ask before replacing it. A wrong guess silently destroys a rule they rely on.

## 4. Fit the existing architecture

- Spread the facts across the skill. Never gather them in one block such as "New information" or "Updates": the reader would have to reconcile two versions of the same topic.
- Follow the split already in place. `SKILL.md` holds the workflow, while details belong in the reference file that covers them. A fact about when the skill should be used belongs in the `description`.
- Match the surrounding style: same heading levels, list format, tone and vocabulary.
- State each fact in one place. If another section needs it, point to it.
- Create a section or file only when nothing existing covers the topic. Keep it as small as the fact requires and put it where a reader would look for it. If you add a file, reference it from `SKILL.md` and say when to read it.

## 5. Add only what was requested

Every changed line must trace back to something the user gave you. Don't add examples, tips, warnings or explanations of your own, and don't reword, reorder or clean up passages the request doesn't touch. The user knows their skill, and an unrequested change is one they have to find and undo.

If you notice a separate problem, mention it in your reply and leave the file alone.

Keep the skill's folder name and `name` unchanged unless the user asks to rename it.

## 6. Check the result

Compare the old and new versions line by line:

- Every fact has an outcome, and none was lost.
- No idea is stated twice, and no outdated version remains.
- Every difference traces back to the request.
- The frontmatter is still valid, and every file the skill mentions exists.

## 7. Deliver

The installed skill may be read-only. If so, work on a copy of the whole folder; editing that copy does not change the user's skill.

- **Only `SKILL.md` changed:** use the session's save tool or proposal card if it has one. Otherwise, send the file.
- **Any other file was added, changed or removed:** package the whole folder as `<skill-name>.skill` (a zip with the skill folder at its root) and send that. Saving it replaces the skill entirely, so a file left out is deleted. If you couldn't read every file, don't send a package, and say so.

Then report briefly what was completed, replaced, added and ignored, and where. Don't say the update is saved until the user has saved it.

## Example

The skill contains:

```markdown
## Images
Export images as WebP.

## Publishing
Publish from the staging branch.
```

The user says: "Add this: use WebP for images, max 200 KB. We publish from main now. Tag every release."

Result:

```markdown
## Images
Export images as WebP, 200 KB maximum.

## Publishing
Publish from the main branch. Tag every release.
```

WebP was already covered, so it is ignored. The size limit completes a rule, `main` replaces `staging`, and tagging is new but belongs under Publishing.
