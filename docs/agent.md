# Connect your AI agent to a bare capsule

This page is for the **capsule owner**: the person (or the operator of an agent platform) who received the
two e-mails from [capsule.keysingate.com](https://capsule.keysingate.com) and wants an AI agent to write its
work into the capsule.

What the capsule gives you: every step the agent takes becomes a page that is signed when it is written.
Later you can hand one page to someone else — a client, an auditor, an insurer — and they check on their own
computer that the page is the one the agent wrote and that nobody changed it since, without asking you or us.

All commands below were run on a throw-away capsule on 26 Nov 2026 (Linux; the same commands work on macOS and,
with `.\ksg-capsule.exe`, on Windows).

## 1. What you have

| File | From | What it is | Who may hold it |
|---|---|---|---|
| `capsule.bin` | e-mail 1 | the capsule itself, 6 MiB; looks like random noise | anyone; it opens only with a key file |
| `client.side` | e-mail 2 | the key file of the side that **writes** pages — the agent's side | the agent (in its working folder) |
| `owner.side` | e-mail 2 | the key file of the owner — you | **only you**; never the agent |
| `ksg-capsule` | [release `bare-beta-2`](https://github.com/keysingate/keysingate-capsule/releases/tag/bare-beta-2) | the program that opens the capsule | you and the agent's computer |

A lost key file cannot be recovered. Keep a backup of `owner.side` and `client.side` in a separate safe place,
not next to a copy of the capsule, and never send them over chat or put them in a repository.

## 2. Prepare the agent's working folder

1. Keep the original `capsule.bin` somewhere the agent cannot reach, untouched.
2. Make a folder for the agent, for example `agent-capsule`, and put into it a **copy** of `capsule.bin` and
   `client.side`. Do **not** put `owner.side` there: the agent does not need it to write, export or show keys.
3. Check that the agent's computer can open it:

```bash
./ksg-capsule --home agent-capsule status
```

The answer is one line of JSON. Two fields matter:

- `"id"` — the **capsule id** (a long string starting with `1220`). Whoever checks a page needs it.
- `"pages"` — how many pages are in the journal. A fresh capsule has 1: page 0, written when the capsule was made.

Why a copy: the agent changes the capsule with every page. If something goes wrong, you still have the
original. Mind one thing: a new copy made from the original does **not** contain the agent's pages. Export
the pages you want to keep from the agent's copy (step 4) before you delete it.

## 3. Tell the agent what to do

Give the agent the folder path and paste the rules below into its instructions (system prompt, task file,
`AGENTS.md`, or the first message). Replace `agent-capsule` with your folder.

````text
You record your work in a KeysInGate capsule. The capsule is in the folder agent-capsule.
Program: ksg-capsule (run it as given by the owner, e.g. ./ksg-capsule).

How to record
1. One step of work = one page, written right when the step happens, not afterwards:
     ./ksg-capsule --home agent-capsule work "<kind>: <what happened>"
   <kind> is one of: input, tool call, decision, result, error.
   Examples:  "input: claim 4417, photo of water damage received"
              "tool call: policy_lookup(P-88) -> covers water damage up to 5000 EUR"
              "result: claim 4417 approved, payout 1200 EUR"
2. The program answers {"pages":N,...}. The page you just wrote has number N-1.
   Keep a list: step -> page number.
3. Keep pages short and factual. A page cannot be changed or deleted after it is written.

What you never write into a page
- keys, passwords, tokens, API keys, the contents of any key file;
- personal data of people that the task does not need;
- anything the owner told you not to record.

What you never do
- never open, copy, ask for or use owner.side;
- never edit capsule.bin, client.side, page-*.json or keys.json by hand;
- never work in another folder or with another capsule;
- never claim a time from the capsule: this capsule class (bare) proves who wrote a page
  and that it was not changed, not when it was written.

If a command fails
- stop; do not retry the same command in a loop;
- keep what is already written;
- report to the owner the command and its error text (without secrets).

When the task is done
1. Export only the pages the owner asks for:
     ./ksg-capsule --home agent-capsule export-page <N>
   Each command writes agent-capsule/page-<N>.json.
   Each command spends one of the capsule's 48 exports, for good: never export
   pages "just in case", never repeat an export that already succeeded.
2. Write the keys file for the checker:
     ./ksg-capsule --home agent-capsule keys
   This writes agent-capsule/keys.json (public keys only).
3. Report to the owner: the list "step -> page number", the exported files,
   and the capsule id from:  ./ksg-capsule --home agent-capsule status   (field "id").
No network is needed for any of this.
````

## 4. Show a page to someone else

Send the checker three things: the page file `page-N.json`, `keys.json`, and the capsule id. They are not
secret: `keys.json` holds public keys only, and a page shows only itself — every other page stays sealed.

The checker downloads the free program `ksg-verify-v2` for their system from the
[release `bare-beta-2`](https://github.com/keysingate/keysingate-capsule/releases/tag/bare-beta-2), checks it
against `SHA256SUMS`, and runs, with no network:

```bash
ksg-verify-v2 --export page-2.json --container <capsule id> --class bare --keys keys.json
```

- `ACCEPTED` (exit code 0): the page is the one the agent wrote and nobody changed it.
- `REJECTED` (exit code 1) with the reason: for example `the page is not under the seal` (the page was edited)
  or `the seal is of another container` (wrong capsule id).

Under `ACCEPTED` the checker prints lines `not established: …`. They say what one page cannot prove on its
own — for a `bare` capsule: when the page was written, who holds the keys, the pages before it. That is the
class, not a fault.

## 5. Limits worth knowing

- One journal holds up to 1000 working pages.
- A `bare` capsule allows 48 exports in its whole life. `ksg-capsule export-page N` gives one page and spends
  one export (checked 26 Nov 2026: after 48 exports the next one answered `the pointwise limit of 48 is spent`). Export the
  pages someone actually needs to see, not the whole journal.
- A capsule with no records locks after 730 days; with records, 365 days after the last one.
- `bare` is for your own internal use and a beta. Details: [docs/bare.md](bare.md).

The older draft [`skills/ksg-container/SKILL.md`](skills/ksg-container/SKILL.md) is for the MCP tools of the
core repository's panel, not for `ksg-capsule`; use this page for `ksg-capsule`.
