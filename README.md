# debug-external-first

(Tiếng Việt: [README.vi.md](README.vi.md).)

A media server I was running hung for ten hours. I read the code, reread it,
added logging, blamed my own setup. The code was fine. One line named a model
the provider had quietly retired weeks before, and the answer had been sitting
in their changelog the whole night. I never looked there, because I was sure the
bug was mine.

That is what this skill is for. It is a debugging reflex for AI assistants: the
moment something hangs, errors, or behaves in a way that makes no sense,
especially in someone else's tool, package, API, or model, the first move is not
to theorize or poke at your own code. It is to ask the community whether someone
already hit this. GitHub issues, open and closed. The changelog. Then Reddit and
forums. Most mystery bugs in another tool are external state that moved
underneath you: a model retired, an endpoint changed, an API deprecated. You can
iterate locally all night and never find it, because the broken thing was never
local.

I learned it twice. The second time, a scheduled task failed and I guessed the
cause wrong four times in a row, each guess confident, each one a fresh detour.
One community search turned up two already-closed reports describing the exact
failure. The fix took minutes, once the search came first instead of last.

## The rule

1. Bug appears. Before theorizing, search the community first: GitHub issues
   (open and closed), then the changelog, then Reddit and forums.
2. Your own memory is a lead, never a finding. No source read just now means no
   cause yet, only a guess wearing the clothes of one.
3. Do not hand the check back to the user when you hold the tools to run it.
4. Only when the external search comes up empty do you debug locally.

## Where this stops

This one is honest about being smaller than its sibling. It was distilled from
two real nights, not put through the adversarial test bank that
`ground-or-abstain` was. It changes your first move; it does not promise the
cause is findable. When the community has not hit your bug yet, the search comes
up empty and you are back to first principles, which is the exact moment knowing
the search was clean is worth the most. And like any prose skill, it cannot stop
a model that would rather guess. It can only make the guess feel like the
shortcut it is.

By the `skill-upgrade` triage this is a reflex-class skill: one rule, a few
triggers, no branching. It deliberately skips the formal test bank and the
contribution apparatus that an engine-class skill earns. Lean is the right size
here, not a missing piece.

## Sibling

Same root rule as `ground-or-abstain`: never assert from training memory, ground
every claim in a source you consulted now. That skill is the always-on
verification discipline. This one is the same instinct, aimed at the single
moment a bug appears.

## Install

    cp -R debug-external-first ~/.claude/skills/

Reload your assistant. The `name` field becomes the trigger. Explicit triggers:
`debug-external-first`, `why is this breaking`, `it hangs`, `it stopped working`,
`tra cong dong truoc`.

## Author

Le Cong Hoang (LCH). Apache-2.0, see `LICENSE`.
