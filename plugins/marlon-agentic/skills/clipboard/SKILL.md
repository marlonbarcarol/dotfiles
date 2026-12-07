---
name: clipboard
description: Use when the user runs /clipboard to copy the message just drafted (or their edited version of it) to the macOS clipboard.
disable-model-invocation: true
---

Copy the message to the clipboard, ready to paste into LinkedIn, email or chat.

1. Pick the text. Use the latest version in the conversation: if the user pasted their own edit of a draft, that edit wins over your earlier draft. If arguments were passed with the skill, they are the text or describe which message to copy.
2. Proofread the user's edit. Fix only grammar, typos and contradictions (such as "before I send my CV" next to "I'm attaching my CV"), keeping their wording and tone. Hold to British English, with no em dashes or semicolons.
3. Copy the plain message body with a quoted heredoc, so quotes, `$` and backticks survive:

   ```bash
   cat <<'EOF' | pbcopy
   <message>
   EOF
   ```

   Copy the body exactly as it should be pasted: no `>` quote markers, no surrounding code fences, no notes.
4. Reply with one line confirming it is on the clipboard, then the message as a block quote. If step 2 changed anything, name each change in that line.
