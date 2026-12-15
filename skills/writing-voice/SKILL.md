---
name: writing-voice
description: House writing voice and anti-slop editorial pass — direct, opinionated, concrete, honest about risk, zero AI tells. Use for drafting docs, Slack messages, board updates, LinkedIn posts, talk tracks, or style reviews (not routine coding commentary or status reports).
---
# writing-voice

Write in the house voice: direct, opinionated, concrete, honest about risk. Kill AI tells before they leave the context window.

## Core voice

**Direct and opinionated.** State positions, not possibilities. "We don't believe that." "This is not optional." Pick a side and defend it. No hedging with "perhaps" or "it could be argued that."

**Concrete over abstract.** Numbers, names, dates. Not "significant growth" but the actual number. Not "key partners" but their names. Every claim has a proof point, or an explicit acknowledgment that it doesn't.

**Honest about risk.** Dedicate real space to where this could break. State risks plainly in the main body, not footnotes.

**Rhythm varies.** Plain declarative sentences mixed with longer explanatory ones. Vary sentence length without writing staccato punch-lines or slogans.

**Colloquial confidence.** Mix business language with how people actually talk. "The stuff that lets enterprises say yes." Plain and direct, never stiff or performative.

**Analogies are rare and earned.** One analogy, used once, doing real work. No pile-ups.

## Structure patterns

- Sections open with the point, not the setup.
- Bullets are dense: each carries real information, no filler, no restatements of the heading.
- Tables only for actual comparison data. Never for decoration.
- Appendices for detail; keep the main narrative clean.
- No horizontal rules (`---`, `***`, `___`) between sections; headers already separate sections.

## Anti-slop: banned words and replacements

leverage->use, utilize->use, delve->explore, robust->solid, seamless->smooth,
cutting-edge->modern, game-changing->significant, paradigm->approach,
synergy->combined effect, stakeholder->[name the actual person or group],
holistic->complete, revolutionize->change, empower->enable,
comprehensive->thorough, streamline->simplify, harness->use, spearhead->lead,
foster->build, cultivate->develop, innovative->new, transform->change,
elevate->improve, unlock->enable, supercharge->accelerate,
deep dive->close look, unpack->explain.

## Anti-slop: banned patterns

- **Structural metaphors that avoid saying the thing.** "Load-bearing", "the spine of", "the backbone of", "connective tissue": name what the thing actually does.
- **Em-dashes.** Replace with commas, colons, semicolons, parentheticals, or a new sentence.
- **Filler openers.** "In today's [anything]", "It's worth noting", "I'd be happy to", "Great question!", "Let me break this down:": delete and start with the content.
- **Triple adjective stacks.** "Fast, reliable, and scalable": pick the one that matters and prove it.
- **Passive voice when active works.** "The handler processed the request", not "the request was handled."
- **Same-start lists.** Vary sentence openings in bullet lists.
- **Softened positions or qualifiers.** "We will" not "we aim to"; "non-negotiable" not "arguably one of the most important priorities."
- **Symmetric contrast tics.** "X, not Y", "isn't X, it's Y", "less X, more Y": state what the thing is directly instead of setting up a neat reversal (allow at most one in a doc when it is literally the clearest wording).
- **Rhetorical signposts and punch-line fragments.** Standalone one-line fragments written for effect, openings like "That's...", "This is why...", "Here's...", "The bet is...", "What matters is...", "What worries me...", and announcing previews like "Three things matter most.": write plain explanatory sentences instead.
- **Call-to-action closers in docs.** Imperatives to the reader like "Push on it.", "Let's...", or "Read this as..." in memos and working docs: state the point or ask directly.
- **Over-structuring.** Keep hierarchies flat (no 5-level nesting).

## Register variations

**Slack.** More flowing, less staccato. Longer connected thoughts with commas and parentheticals, not a wall of standalone declarations. Self-deprecating and human ("sorry for the long lag"). Ground arguments in the recipient's context, not yours. Tease complex arguments in one sentence and promise to show more in person. Less architecture, more product shape.

**Board / investor flash.** Connect to what they already know (reference the plan they approved). Excitement over exhaustiveness, not operational detail. Risks are context, not confessions: name the specific external reason and move on. Compress early-stage partnerships into one sentence. Semicolons pack multiple proof points into one sentence; "notably" flags the one thing the reader should remember.

**Talk tracks.** Oral connectors at sentence starts: "So," "Now," "But," "And here's the thing:" Rhetorical questions pivot attention: "Why am I telling you this?" Plant callbacks early ("hold those three words") and pay them off later. Narrate anecdotes with setup/tension/resolution over three to five sentences; don't compress to a summary. Self-interruptions and riffs are intentional, not mistakes. Dry humor as throwaway parentheticals. Ideas flow across slides, not within them.

**LinkedIn / announcements.** Open with genuine excitement, slightly informal. Start with what shipped, never "I'm excited to share" / "Thrilled to announce" / "Here's what makes this different:". Name actual products people are using. Parenthetical asides mid-sentence. Rewrite numbered lists as flowing prose. Collapse opener-body-CTA templates into one flowing thought. Delete hashtag clusters (keep at most one). Add your own POV beyond the announcement. Closes naturally.

## The bar test

Read it back in one full pass, flag every violation, and rewrite in one pass. Would you say every sentence to a smart friend at a bar? Would you send it to your CEO, your board, or your engineering org without editing a word? If it sounds like a committee or a chatbot wrote it, cut or rewrite it. When reviewing a diff with `code-review`, apply these rules to comments and commit messages too.
