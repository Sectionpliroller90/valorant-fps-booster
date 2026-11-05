# Contributing to FPS Booster for Valorant

Thanks for helping. Small, focused contributions are the easiest to review.

## Ways to contribute

| You are | You can |
|---|---|
| A player | Report bugs, share benchmark results, suggest settings in [Discussions](https://github.com/Sectionpliroller90/valorant-fps-booster/discussions) |
| A translator | Add or improve a locale in `locales/` and translate `README.<lang>.md` |
| A developer | Fix a [`good first issue`](https://github.com/Sectionpliroller90/valorant-fps-booster/labels/good%20first%20issue), add a tweak, improve the benchmark |
| A designer | Improve the UI. Sources and rules live in [`design/`](design/DESIGN.md) |

## Development setup

```bash
git clone https://github.com/Sectionpliroller90/valorant-fps-booster.git
cd valorant-fps-booster
# toolchain: Rust stable, Node 20+, pnpm
pnpm install
pnpm tauri dev
```

## Rules for new tweaks

A tweak is accepted only if it:

- changes the game's settings file, the game's launch options or a documented Windows setting, nothing else;
- never touches the game process, game files, Vanguard or graphics driver internals;
- can be restored exactly, and is listed with its old and new value;
- comes with before and after benchmark results (average, 1% low, PC latency) from at least one PC.

"Registry tweaks" copied from forums without a measurable effect are not accepted.

## Pull request checklist

- [ ] One logical change per PR, linked to an issue (`Closes #123`)
- [ ] `pnpm lint` and `cargo test` pass
- [ ] UI changes include re-rendered screenshots (`python design/render.py .`, see `design/DESIGN.md`)
- [ ] User-facing changes are added to `CHANGELOG.md` under **Unreleased**
- [ ] Commits follow [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `docs:`)

## Code of conduct

Be kind and constructive. No cheats, no requests for cheats, no harassment.
