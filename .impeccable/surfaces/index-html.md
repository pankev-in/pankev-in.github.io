---
version: 1
slug: "index-html"
primary_target: "index.html"
related_targets: []
---

# Surface brief: pankev.in homepage (index.html)

Scope: the single page at `index.html`. Visitor mode: Persuade. Audience: investors and partners, prospective hires and peers, and anyone searching the name. Job: in under a minute, know who Kevin is, what he believes, and where to go next (Multus from the role line, or one of five links; no email by the owner's decision). Content: the verbatim copy in PRODUCT.md, nothing added. Constraints: static HTML on GitHub Pages, no build; light and dark themes with a persisted toggle; keep meta, Open Graph and Twitter tags.

Chosen direction: "One Slide" (the Apple keynote slide), picked by the owner from the safer lineup after two re-rolls. Build path: code-led (the project's recorded default); the chosen decision comp `.impeccable/mocks/decision/keynote.png` is the critique reference, not an approved comp.

Memorable moment: the thesis sentence at slide scale, alone on black.

Owner decision during build: dark is the default theme (the owner picked the black slide); the toggle switches to the white theme and remembers the choice.

## Direction contract

THESIS: The page is one keynote slide: the sentence "AI will become as good at biology as biology is verifiable." at slide scale is the whole design. It refuses the category's centred name-over-a-row-of-links card and the incumbent's cream paper and serif.

OWN-WORLD: Keynote's Black theme: true black ground, off-white display ink, two greys for the sub-line and the footer, no accent colour, no ornament, no imagery. The White theme mirrors it (near-white ground, near-black ink). One self-hosted grotesk, Schibsted Grotesk (variable), for every voice, tight display tracking; its serifed capital I keeps "AI" from reading as "Al". Geist and Mona Sans were tried and rejected by the overused-font check. Links are plain text that brighten and gain a drawn underline.

STORY: The visitor reads one sentence and understands the stance; the sub-line tells them what he builds; the footer tells them who he is (Multus links from the role line) and gives five more exits; there is no email by the owner's decision. They leave through one link.

FIRST VIEWPORT: Full viewport, one slide. Top-left: "Kevin Pan" small and semibold, like a presenter title; top-right: the theme toggle. Left-aligned at the same margin: the headline at slide scale (7.4vw, capped at 8rem, three lines at 1440 with "verifiable." alone on the last line), the sub-line under it in grey on two lines. Bottom edge: role and city at the left, the five links (LinkedIn, X, Scholar, Writing, GitHub) in one row at the right, on one baseline. The links are the primary action and are visible without scrolling at 1440x900 and 390x844.

FORM: Apple keynote slide, position 1 of the safer-register lineup; seed:b15b82b82725c8a5. Signature interaction: the theme toggle is a slide transition, a whole-slide dissolve from Black to White theme (View Transitions API, instant fallback). Motion grammar: one keynote "build" on load: the headline comes into focus (blur to sharp with a slight rise), then the sub-line and footer follow; content visible by default, off under reduced motion.

FINISH: unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance

## Unresolved

- Whether dark should stay the default or follow the visitor's system setting (owner can switch later).
- Favicon redrawn as a plain dot in the new palette; no logo exists.
