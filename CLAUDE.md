# wire-landing

The marketing site wire.mn. Next.js 16 (App Router), Tailwind CSS 4, next-intl.

This repository is public: nothing internal in code, comments, commits or pull requests.

## Commands

**On a laptop do light work only.** The complete `pnpm build` and `pnpm test` run in CI. Here run what your change touches: `pnpm exec vitest run <file>`, `pnpm typecheck` and Prettier.

```bash
pnpm install --frozen-lockfile --ignore-scripts
pnpm dlx prettier@3.9.6 --check .
pnpm build                              # before typecheck
pnpm typecheck
pnpm test
.claude/skills/verify/local.sh start    # the site on this computer, see /verify
```

Node 24. Do not run `build` while `next dev` runs. Do not commit the `AGENTS.md` that `next dev` writes.

## Where things are

| Path | What |
|---|---|
| `app/[locale]/` | Pages |
| `messages/`, `content/<locale>/` | All texts, in Mongolian, English, Chinese and Korean |
| `messages/glossary.md` | The words to use in each language |
| `i18n/`, `proxy.ts` | Languages and addresses |
| `lib/company.ts` | Company name and contacts: the original of a copied file |
| `lib/connectors.ts` | The one list of payment connectors |

## Conventions

- Mongolian is the source. Every text exists in all four languages, never in a component (`test/no-hardcoded-copy.test.ts`).
- No guillemet or dagger characters anywhere (`test/no-banned-chars.test.ts`).
- No payment brand outside `lib/connectors.ts` (`test/brand-names.ts`).
- Server components by default, strict TypeScript, no `any`.
- Conventional commits, in English. Before every commit: `/verify`.
