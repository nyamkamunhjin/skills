---
name: article-artifact
description: Use when the user asks for an artifact or HTML page that explains something to read — how a branch, feature, PR or system works, a change summary, a report — or asks for "the article style", "the blog style" or "the same style as before". Not for dashboards, slides, spreadsheets or app UI.
---

# Article artifact

A quiet one-column article in the style of the claude.dev blog: section tree on the left, small mono headings, thin-bordered figures, dark and light themes. The user chose it after rejecting a denser page as very hard to read, so ease of reading comes first.

## Steps

1. Get the facts from the source first. Recheck any claim that something is broken or missing.
2. Copy `template.html` (next to this file) to a new HTML file. Keep its CSS and shared script. Replace the sample text, sections and `sets` data, and delete the figures you don't use.
3. Render it with headless Chrome at about 1280px and 500px wide and look at every section, not only the top.
4. Create the artifact. To change an existing one, update it at the same link.
5. Reply with the link, the main points and what was not checked.

## Writing

- Open with the short version: what it is, how it flows, and the biggest problems.
- Plain words, short paragraphs, one idea each. Bold only the key point.
- Use the real roles from the system (member, organisation, admin). Don't invent named people or companies; that confused the user.
- Show only the few code lines that matter and link to the rest.
- Say what doesn't work yet, and whether it was run or only read in code.
- Usually 5 to 9 sections. The tree links must match the section ids and order.

## Figures

Use one only where it explains better than a sentence.

| Need | Use |
|---|---|
| Before and after, or who talks to whom | `.flow` with `.box` and `.wire`; `.hot` on the one box that matters |
| Cases, statuses or roles | `.tabs` with a matching key in `sets`; drop `.checks` if there is no list |
| Code or a file list | `.bar` and `pre`; lines starting with `+` or `-` are coloured |

Don't add cards, gradients, shadows, rounded corners, large numbers or extra accent colours.
