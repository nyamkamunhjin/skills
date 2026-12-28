---
name: minimal-code
description: Write the smallest change that does what was asked. Use for any task that writes or edits code, config or tests, especially when the user says "minimal", "keep it simple", "follow the plan", or "don't add anything extra". Covers scope, comments, reuse of existing patterns, and when to ask before adding anything.
---

# Minimal code

Make the smallest change that fully does what was asked. Nothing more.

## Rules

1. **Do only what was asked.** No extra features, options, parameters, flags, config, variables, helpers or abstractions. No "while I'm here" cleanups.
2. **No unnecessary comments.** Write one only when the code can't show why (a non-obvious reason). Never describe what the code does. No TODOs, and no docstrings the surrounding code doesn't have.
3. **Match what already exists.** Copy the closest existing example: its structure, names, error handling and formatting. Add no new patterns or libraries. Don't refactor or reformat lines you aren't changing.
4. **Reuse before writing.** Search for an existing function, type or constant first. Add a new one only when none fits.
5. **No speculative code.** No handling for cases that can't happen, no extra defensive checks, no fallbacks, no compatibility shims, and no config for a value that has only one setting.
6. **Tests and docs:** add them only when the user asked or the repo requires them. Follow the existing style, and say that you added them.
7. **Follow the plan strictly.** If an approved plan exists, build exactly that. If something forces a change, stop and say why before changing it.
8. **Confirm before adding anything beyond the request:** a new file, dependency, variable, endpoint or option, a change to a file the plan doesn't name, or a large rewrite. Ask one short question and recommend the smaller option.

## Before finishing

- Read your own diff. Remove anything the request doesn't need: unused imports or variables, debugging leftovers, comments, formatting-only edits.
- Report briefly what changed.
- Mention problems you noticed but didn't fix, instead of fixing them.
