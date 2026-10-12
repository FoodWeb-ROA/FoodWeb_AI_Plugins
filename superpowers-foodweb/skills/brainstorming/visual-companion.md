# Visual Companion Guide

Show mockups, diagrams, and options on a Claude Artifact: a private web page
published from this session that your human partner opens at a claude.ai
link. There is no server to run.

## When to Use

Decide per question, not per session. The test: **would they understand
this better by seeing it than reading it?**

**Use the page** when the content itself is visual: UI mockups and
wireframes, layout or navigation structures, side-by-side design
directions, look-and-feel questions, and diagrams (architecture, data
flow, state machines, entity relationships).

**Stay in chat** when the answer is words: requirements and scope,
conceptual A/B/C choices, tradeoff lists, API and data-model decisions,
clarifying questions.

A question *about* a UI topic is not automatically a visual question.
"What kind of wizard do you want?" is conceptual — chat. "Which of these
wizard layouts feels right?" is visual — the page.

## Before the First Screen

The page is published with the `Artifact` tool. That tool requires its
`artifact-design` skill to be loaded before you write the file — load it
now, and follow its page contract (title, tokens, light and dark themes,
phone width). If you will collect clicks (below), also load
`artifact-capabilities` before declaring any capability; it is the
authority on capability names and call shapes, not this guide.

**No `Artifact` tool in this session:** write the same self-contained HTML to
`.superpowers/brainstorm/<topic>.html` in the project, check that
`.superpowers/` is git-ignored (add it if not), give your human partner
the absolute path to open in a browser, and take all feedback from chat.
Skip the click-collection section.

## One Page, One Link

Write one HTML file per brainstorm in your scratchpad directory, named for
the topic:
`checkout-flow.html`. Publishing the same file path again redeploys to the
same URL, so your human partner keeps one tab open for the whole
brainstorm.

- **First publish:** pass the file, a one-word `icon` (e.g. `layout`), and
  a one-sentence `description`. Send the link with your summary.
- **Each new screen:** rewrite the file and publish the same path again —
  the open tab reloads to it. Put the current question at the top. Keep
  earlier screens below it, collapsed under "Earlier", with the choice
  that was made, so the page doubles as a record of the decisions.
- **Never put secrets, credentials, or customer data on the page.**
  Artifacts are private by default, but anything on one can be shared
  later.

## The Loop

1. **Publish the screen.** Each screen states its question in a heading
   ("Which layout feels more focused?", not "Pick one") and shows 2–4
   options. Scale fidelity to the question: wireframes for layout, polish
   only for polish questions. Use real content when placeholder text would
   hide the design problem.
2. **Tell them what's there and end your turn.** One line on what the
   screen shows ("Three layouts for the order page"), the link, and the
   question. Ask them to answer in chat; clicking an option on the page is
   optional.
3. **On your next turn**, their chat message is the primary feedback. If
   the page collects clicks, read them too and merge the two; the click
   history can show hesitation worth asking about.
4. **Iterate or advance.** If feedback changes the current screen,
   republish with a revised version. Move to the next question only when
   the current one is settled.
5. **Returning to chat-only questions:** republish with a banner at the
   top — "Settled: layout B. Continuing in chat…" — so they aren't left
   looking at a resolved choice.

Comments your human partner leaves on the page can also reach this
session when the publish result confirms the session is watching the
artifact; read them with the `ArtifactComments` tool. Don't claim a watch
the result didn't confirm.

## Collecting Clicks (optional)

When structured picks would help (several screens, multi-select, a
prototype they click through), give the page the `db` capability: declare
`capabilities: {db: {}}` on the first publish and omit `capabilities` on
later publishes so the declaration carries forward. The page writes one
document per click to a `picks` collection; read them with the
`ArtifactData` tool (`list` on `picks`) on your next turn. The page must
work without the capability — `claude.use("db")` resolves `null` when it
isn't available, and then clicks just highlight locally.

```html
<style>
  .option { display:block; width:100%; text-align:left; padding:12px 16px; margin:8px 0;
            border:2px solid var(--border, #d0d0d0); border-radius:8px; background:none; color:inherit; }
  .option.selected { border-color: var(--accent, #2563eb); }
</style>
<h2>Which layout works better?</h2>
<p class="subtitle">Consider readability and visual hierarchy.</p>
<div class="options" data-screen="layout">
  <button class="option" data-choice="a"><b>A</b> Single column — focused reading</button>
  <button class="option" data-choice="b"><b>B</b> Two column — sidebar navigation</button>
</div>
<script>
  let db = null;
  window.claude?.use?.("db").then((ns) => { db = ns; });
  document.querySelectorAll(".options").forEach((group) => {
    group.addEventListener("click", (e) => {
      const opt = e.target.closest(".option");
      if (!opt) return;
      group.querySelectorAll(".option").forEach((o) => o.classList.toggle("selected", o === opt));
      db?.collection("picks").add({
        screen: group.dataset.screen,
        choice: opt.dataset.choice,
        text: opt.textContent.trim(),
        at: Date.now(),
      }).catch(() => {}); // a refused write leaves the local highlight
    });
  });
</script>
```

After the first publish with `db`, run one `ArtifactData` `list` of
`picks` to confirm the collection reads back (empty is fine), and tell your
human partner in one line that clicks are recorded.

## Design Tips

- **2–4 options per screen.** More than that and the question gets lost.
- **Explain the question on every screen**, not just the first.
- **Keep mockups simple:** layout and structure first, not pixel-perfect
  design.
- **Diagrams:** inline SVG that reads in both light and dark themes.
- **Prototypes they click:** fine for a flow question, but label them
  throwaway; keeping one is a new request (see the HARD-GATE in SKILL.md).
