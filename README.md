# Ideas

A running list of project ideas — things to build, explore, or noodle on.
Mostly identity and IAM adjacent, occasionally not. Some I'll ship, some I
won't, but I want them written down somewhere I'll actually come back to.

---

## Writing-shaped ideas

Low overhead, mostly markdown, easy to chip away at.

### TIL (Today I Learned)

One markdown file per learning, organized by topic. Even three sentences about
a Grouper gotcha or an OIDC claim quirk is worth capturing — future me will
thank past me.

Suggested structure:

```
til/
├── README.md
├── grouper/
│   └── 2026-05-25-composite-group-membership-evaluation-order.md
├── saml/
│   └── 2026-05-26-nameid-format-vs-attribute-confusion.md
├── oauth/
├── bash/
└── git/
```

Simon Willison's TIL repo is the canonical example of the format.

### Reading notes

One file per paper, blog post, RFC, or NIST publication. The identity space
has endless reading material worth processing rather than just skimming:

- NIST SP 800-63 series (Digital Identity Guidelines)
- IETF OAuth WG drafts and RFCs (e.g. RFC 9470, Step Up Authentication)
- IDPro Body of Knowledge articles
- Identity Unlocked podcast back-catalog
- InCommon / Trusted Access Platform documentation as it evolves

One paragraph of "what it says" plus one paragraph of "what I think."

### Curated link collection (awesome-list style)

A focused, well-maintained link list in the `awesome-*` tradition. Niches that
don't have a great list yet:

- `awesome-trust-and-identity`
- `awesome-higher-ed-tech`
- `awesome-incommon`

### Decision log / ADRs

Architectural Decision Records for IAM topics worth thinking through in public.
Generic or hypothetical, no employer specifics. Examples:

- "Composite group hierarchies for student worker accounts"
- "When does a student ID number stop being directory information?"
- "Group naming conventions: role-based vs attribute-based access"

One ADR per file, standard ADR template.

---

## Build-shaped ideas

A bit more involved, but still bounded.

### Dotfiles

Aliases, shell functions, tmux bindings, editor config, git config. Naturally
accrues tweaks over time because there's always one more alias to add.

### Personal scripts / utilities

Small tools I'll actually use day-to-day. Identity-flavored:

- JWT pretty-printer / decoder
- SAML response decoder (base64 → inflate → pretty-print XML)
- LDIF diff tool
- eduPerson attribute lookup CLI
- Grouper WS request helpers
