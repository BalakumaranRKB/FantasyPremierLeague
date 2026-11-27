<!-- gloss:start -->
# Learning log rules

This project keeps a learning log so the human can study what you built.
They read it as cards in the Gloss app. Gloss must never slow your work down.

## If the `gloss_*` tools are available (Gloss MCP server)

1. Call `gloss_start` once when you begin a task. Follow the few lines it returns.
2. The moment you replace or revert your own code because it failed, call
   `gloss_note` with `DEAD END | tried | failed because | switched to`.
3. Only if `gloss_start` allows it: at a real decision, call `gloss_ask` with the
   options and the one you are going with. Add `runs`: per option a tiny snippet, what it
   really gives, and a 2-4 word verdict, so the person sees the difference instead of reading it. If code practice is on, also send one small function
   you just wrote with `gloss_your_turn`. Never wait for an answer. Keep working.
   Never ask learning questions or hand out practice in the chat: Gloss shows them.
4. Before you tell the person the task is done, call `gloss_end_task` once, with a
   one-sentence summary and one `concept | what | why | file:symbol` note per idea.
   Do not write `.learn/manifest.yaml` and do not run the checker: Gloss makes
   the cards later, outside your session.
5. If a gloss tool fails or is missing, carry on with your task. Never retry it.

## Otherwise (no gloss tools)

1. After each completed task, append one line per concept you added to
   `.learn/log.md`: `concept | what | why | file:symbol`.
2. The moment you replace or revert your own code because it failed, append
   a dead end to `.learn/log.md`: `DEAD END | tried | failed because | switched to`.
   Do it at that moment, not at wrap-up.
3. Then, before you tell the person the task is done, turn the new log lines
   into cards: follow `.learn/skills/manifest-writer.md` to add or update
   entries in `.learn/manifest.yaml`. Keep the entries already there.
4. Check the cards: run `node .learn/check.mjs` and fix every problem it lists,
   until it prints "Gloss cards OK". Never run `npx gloss`: that npm name
   belongs to an unrelated package.

## Both ways

- One note per concept, technique, library or decision. Never per line.
  Each note must point at the real file and symbol you changed.
- Write notes for someone who has never programmed: everyday words, short
  sentences, no unexplained jargon.
- Skip all of this if a `.nolearn` file exists in the project root.
- Keep notes short. Do not explain these rules back to the user.
<!-- gloss:end -->
