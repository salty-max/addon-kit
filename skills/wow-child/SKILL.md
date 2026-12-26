---
name: wow-child
description: The family's addendum to the child skill, for a session inside ~/code/wow-addons: the repositories table, the models by kind (opusplan, Opus for prose), every decision taken in the opener (the push go included), and push waves. Use together with child (the family's CLAUDE.md names it, as child's step 0 asks).
---

# /child in the family

Load `child` first: it is the general procedure (finding the tools, opening
the child, seeing it through, the dispatch). The family differs here.

- **Tools**: `addon-kit/` (`bun addon-kit/session.ts`, `board.ts`, `status.ts`).
- **Repos**: the family CLAUDE.md's table names every repository; the main
  one first, every one it writes on the card. The pre-commit lock is per
  repository (`board.ts held <repo>`).
- **Models by kind**: `session.models` is `code = opusplan`, `prose = opus`.
  Code is Sonnet outside plan mode; prose, voices, translations and design
  are Opus (from a Sonnet opener the child starts on Sonnet and
  `set_session_model` moves it up). The dispatch runs on Opus at medium
  effort: it argues and decides with the user. A child's model is always
  passed, and a prose or plan child raised to `high` after its start (`child`,
  step 4). Its cost to judge against is
  $26 over 283 turns, about 18% on top of its children.
- **Every decision is taken in the opener** (`[session] decisions =
  "opener"`, 21 November 2026, the user: "Again I should not have to go to
  another session to approve something"; from 29 October 2026 until then a
  go was asked in the child's own session, because a go given in a child
  never reached the opener, which could not verify it). A child asks the user
  nothing: it sends each question (a push, a merge, a release, a store
  upload, any choice) to its opener by SendMessage with the options and its
  recommendation, and stops. The opener asks the user with the question tool
  (their answer, in the opener, is the go: no quote to check), the child's
  options word for word, never paraphrased, then acts on the answer or
  relays it to the child quoted, and names any other card's commits below
  the child's first. A go covers everything its question named and nothing else: a push go
  never covers a deploy, a release or a store upload the question left out.
- **The opener runs the commands that need a go** (`git push`,
  `release.sh`, `gh release`, `gh workflow run`, a merge, `store.ts
  --apply`, `gh repo create`, a secret or a variable set, a deploy): the
  go is asked once, in the session the user is in, so a child hands over what to run (repository, sha range,
  notes file) and stops. A release commits and tags in the addon: the
  opener first holds a card naming that repository (`board.ts add`, or
  `set --repos`, once the child's card no longer runs there), or the
  pre-commit lock refuses it.
- **A test in the game or a review** is still the user's to do: the child's
  card says so and its report goes to the opener, which relays it in one
  line. The user brings the findings to the session they are in, which sends
  each to the card's own session by SendMessage (a new session when that one
  is closed).
- **A plan's approval comes to the opener** ("Plan comes here", the user,
  21 November 2026). Never `--plan`: leaving plan mode always asks the user
  in the session that plans, and nothing routes it to the opener. A task that
  needs a design settled first (the opener's call, never a question for the
  user) is opened as an Opus child, `--kind prose` without `--plan` (from a
  Sonnet opener a desktop child starts on Sonnet, so `set_session_model`
  moves it to Opus before it plans). Its brief says: take your card first (the board's usual
  first write), write the plan, set the card `waiting-review`, send the plan
  to the opener by SendMessage and stop, and build only after the opener
  relays the user's answer quoted, setting the card running again first
  (mind a `held:`: a waiting card holds nothing). The opener asks the user
  through the question tool (the plan whole, or its file in the shared notes
  folder, and the child's open choices word for word). On an approval of a
  code task it moves the child to Sonnet with `set_session_model` FIRST and
  relays the answer after, because the relay wakes the child and it builds
  on whatever model it is on (a prose task stays on Opus, and an amended
  plan stays on Opus too). A CLI child can't be moved by that tool (not
  verified that a `claude --bg` session can change model mid-run): for a
  code task the opener opens the build as a new `--kind code` child, handed
  the approved plan, and closes the plan child.
- When the user works in a family session directly, that session is the
  opener of the children it opens.
- **Pushes in waves** across several repositories (order, CI between):
  `wow-releasing`.
- **The folder stays the family's**: a child is opened with
  `use_worktree: false` in `~/code/wow-addons` (the family's config leaves
  `[session] worktrees` false: shared checkouts and the lock, the board's
  choice of 3 November 2026); never a bare `cd` in Bash
  (the root settings pin the working directory).
- The harness itself is edited in `harness/`, then synced into `addon-kit/`
  (`wow-harness-init`): a change to `session.ts`'s prompt is made there.
