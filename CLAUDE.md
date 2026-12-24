# fuzdev/.github

> the fuzdev org's public face on GitHub: the org profile and the default community health files

This is the special `.github` repository for the
[fuzdev](https://github.com/fuzdev) organization. GitHub reads it in two
ways, and both are the whole point of the repo:

1. **Org profile.** `profile/README.md` renders at the top of
   [github.com/fuzdev](https://github.com/fuzdev), above the pinned repos.
   It's the first thing visitors see, so it presents the Fuz stack. The
   canonical stack page is [fuz.dev/stack](https://www.fuz.dev/stack); the
   profile README is its GitHub-flavored companion and links to it rather
   than competing with it. Only this exact path is the profile: a `README.md`
   at the repo root shows on this repo's own page, not on the org page.
2. **Org-wide defaults.** `CONTRIBUTING.md`, `SECURITY.md`, and
   `CODE_OF_CONDUCT.md` apply to every fuzdev repo that lacks its own copy.
   GitHub surfaces them in each repo's issue and PR flows and Security tab.

There's no build, no tests, no CI. The one moving part is the generated
profile README, below, and the `package.json` exists only to run its gen;
everything else is hand-written markdown, and the only "check" is reading the
rendered result on GitHub after pushing.

Conventions and standing rules: the [fuz-stack skill](https://docs.fuz.dev/skills/fuz-stack).

## The generated profile

`profile/README.md` is generated, so don't edit it: `profile/README.gen.md.ts`
writes it, importing the stack data (`stack_layers`, `foundation_groups`, and
the status legend) from `fuz.dev/stack.ts`. That module is fuz.dev's
`src/routes/stack/stack.ts`, exported under that name by fuz.dev's
`package.json`, and it's the single source of truth for what the stack
contains; fuz.dev's `/stack` page and this README are two renderings of it.

`package.json` declares fuz.dev as `"fuz.dev": "file:../fuz.dev"`, so the
fuz.dev checkout must sit beside this repo, and installing links it into
`node_modules`. It also declares what Gro's library loads: its peers
`@fuzdev/fuz_util` and `@fuzdev/fuz_schema`, and fuz_util's peer `esm-env`,
which gro needs installed to run a gen. gro refuses a peer outside the range it
declares, so these versions follow gro's.
Install once; the link reads fuz.dev's working tree, so editing `stack.ts`
needs no reinstall:

```bash
npm install
```

`npm install` also rewrites `package-lock.json` when fuz.dev's own dependencies
have changed.

gro reads the linked checkout whole, so it refuses the gen until this machine
trusts that directory for this repo. `gro trust`, run in this repo's root, does
that. It's for whoever owns the machine, so an agent asks for it instead of
running it.

Editing the stack means editing `stack.ts` in fuz.dev, then regenerating here:

```bash
gro gen profile/           # regenerate
gro gen profile/ --check   # verify the committed README matches
```

Without the link the gen fails naming the missing `fuz.dev` package; there's no
fallback. `npm install` succeeds without the sibling, leaving a dangling link,
and the gen then fails the same way. The manifest exists for the gen only:
`gro check` doesn't apply here (no typecheck, no tests). The gen imports fuz.dev
by name because gro refuses a relative import that leaves the repo. Commit the
regenerated README with the fuz.dev change, so the org page never shows a piece
the site doesn't.

The gen file owns everything that isn't data: the hero, the intro prose, the
section ordering, how a piece renders as a line, and the footer links.
`profile/logo.svg` is a copy of fuz.dev's `static/logo.svg`, so a change there
is copied here by hand.

## Conventions

- **Keep it pointing outward.** These docs link to fuz.dev for anything that
  can change (contributing process, stack details) instead of duplicating it.
  Short files that stay true beat long ones that drift.
- **Writing voice** matches fuz.dev and the package READMEs: plain, direct,
  lowercase-friendly, no marketing register.
- **GitHub-flavored markdown only.** No external badge services or hosted
  images; assets live in `profile/`. Code spans stand in for chips, emoji is
  fine sparingly, mermaid renders natively if a diagram earns its place.
- Pushing publishes immediately. Everything here is public.
