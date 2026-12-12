# unslop-pitch

By Ethan Cho ([@EthanChoMR](https://x.com/EthanChoMR)).

unslop-pitch is a skill for Claude Code and Codex that fixes the pitch of a vibecoded website, not just its looks. UI unslop tools remove purple gradients, glows and emoji labels. This one reads the page the way a first-time buyer and an early-stage investor do, and asks whether anyone can tell what it is, who it is for, why it beats what they use today, and why they should believe it.

It audits four things, writes a before/after rewrite for you to approve, then applies the approved copy and section order in code without breaking the layout:

1. **5-second clarity.** What is it, who is it for, what do I get. Kills "supercharge", "revolutionize" and "seamless AI-powered platform".
2. **Positioning and wedge.** Names the buyer, the real alternative, and the one thing this product does better.
3. **Proof and trust.** Flags unverifiable "10,000+ users", empty logo bars and stock testimonials, and replaces them with real proof, the product itself, or honest early-stage framing. It never invents proof.
4. **Offer, pricing and CTA.** One primary CTA worded as the outcome, pricing stated as the product actually charges, and real risk reversal.

It works on a codebase or on a live URL. With only a URL it returns the audit and rewrite as a report.

## Install

Claude Code, in every project:

```bash
claude plugin install unslop-pitch --marketplace Barac9492/unslop-pitch
```

On an older Claude Code without `--marketplace`:

```bash
claude plugin marketplace add Barac9492/unslop-pitch
claude plugin install unslop-pitch@barac9492
```

Then start a new session, or run `/reload-plugins` in an open one.

Codex, with the skill installer:

```
$skill-installer install https://github.com/Barac9492/unslop-pitch/tree/main/skills/unslop-pitch
```

Or copy it by hand:

```bash
git clone https://github.com/Barac9492/unslop-pitch
mkdir -p ~/.agents/skills && cp -r unslop-pitch/skills/unslop-pitch ~/.agents/skills/
```

For Claude Code without the plugin, copy the folder to `~/.claude/skills/unslop-pitch/` instead.

## Use

In Claude Code, type `/unslop-pitch`. In Codex, type `$unslop-pitch`. Or just ask in your own words.

```
/unslop-pitch my landing page
/unslop-pitch the hero of https://example.com
/unslop-pitch pricing page, keep the design, just fix the copy
/unslop-pitch audit only, don't edit anything
```

It shows the audit and the before/after rewrite before editing, so you can steer it. If the pitch is already clear and specific, it says so and suggests a few small changes.

## Pairs with UI unslop

Run a UI unslop skill such as [heydamir/unslop](https://github.com/heydamir/unslop) to fix how the page looks, then run unslop-pitch to fix what it says. Or the other way around: the copy length it settles on helps the layout.

## License

MIT
