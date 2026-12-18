# Contributing to LegalEase

Thanks for your interest in LegalEase! Contributions of all sizes are welcome.

## Before you start

- **Open an issue first** for anything bigger than a small fix, so we can agree on the approach before you put in the work.
- **Keep pull requests small and focused.** One change per PR is much easier to review.
- **Use [Conventional Commits](https://www.conventionalcommits.org/)** for commit messages and PR titles, e.g. `fix: handle empty input` or `feat: add export command`.
- **Be kind.** This project follows the [Code of Conduct](CODE_OF_CONDUCT.md).
- **Security issues:** please don't open a public issue. See [SECURITY.md](SECURITY.md).

## Development

You need Node.js 22, pnpm, and (for the full local stack) Docker and the Firebase CLI. [mise](https://mise.jdx.dev) reads `.mise.toml` and provides Node and pnpm plus the tasks below.

```sh
mise run install          # pnpm install && (cd functions && npm install)
mise run dev:local        # Docker services + Firebase emulators + frontend
mise run dev              # frontend only, against production Firebase
mise run build            # build frontend and functions
mise run test             # frontend tests
```

The checks CI runs (`.github/workflows/ci.yml`):

```sh
# frontend
cd frontend && pnpm install --frozen-lockfile && pnpm run lint && pnpm run typecheck && pnpm run build
# functions
cd functions && npm ci && npm run build && npm test
# Firestore rules (needs Java for the emulator), from the repo root
pnpm install --frozen-lockfile && pnpm test:rules
```

See the README's "Local Development" section for emulator details and service URLs.

## License

By contributing, you agree that your contributions will be licensed under the MIT License, the same licence as the project (see [LICENSE](LICENSE)).
