# heirbaut.nl

Hugo blog met het [Beautiful Hugo theme](https://github.com/halogenica/beautifulhugo), geïntegreerd als Hugo module en **zonder NodeJS** (zowel lokaal als in CI).

## Prerequisites

- VS Code
- VS Code extension: **Dev Containers**
- Rancher Desktop (Docker-compatible)

## Starten (devcontainer)

In de repo root:

1. Open de folder in VS Code
2. `Dev Containers: Reopen in Container`
3. In de container terminal:

- Start dev server: `hugo server --bind 0.0.0.0 --port 1313 --buildDrafts`
- Open: `http://localhost:1313`

## Theme integratie (Beautiful Hugo)

We gebruiken **Hugo Modules** (Go modules) om Beautiful Hugo te integreren:

- Geen theme fork
- De versie staat vast in `go.mod`; `go.sum` bevat de checksums
- Overrides gebeuren via Hugo’s standaard lookup order in `layouts/`, `assets/`, `static/`

Pinnen:

- Beautiful Hugo is gepind in `go.mod` (`github.com/halogenica/beautifulhugo/v5 v5.2.1`).
- De module wordt geïmporteerd in `config/_default/hugo.toml`.
- Thema-instellingen en auteur/sociale links staan in `config/_default/params.toml`.

De site gebruikt de standaardopmaak en meegeleverde assets van Beautiful Hugo; een npm-build is niet nodig.

## Content

- Posts: `content/posts/`
- Tags: front matter `tags: [...]` (taxonomie `tags`)

Nieuwe post:

- `hugo new content posts/mijn-post.md`

## Build

In de repo root:

- Productie-build: `hugo --minify`
- Output: `public/`

## Checks (HTML/link)

We gebruiken `htmltest` (Go binary, geen Node):

- Run: `htmltest`
- Config: `.htmltest.yml`

## CI/CD (GitHub Actions)

- CI & staging: `.github/workflows/ci.yml`
  - build: `hugo --minify`
  - checks: `htmltest`
  - deployt bij een push naar `main` of een handmatige run op `main` naar `test.heirbaut.nl`, pas nadat `htmltest` geslaagd is.
- Deploy naar productie: `.github/workflows/deploy-production.yml` deployt alleen handmatig naar `www.heirbaut.nl` nadat `ci.yml` op `main` voor dezelfde commit geslaagd is.
- Beide workflows deployen `public/` via `rsync` over SSH en verwijderen ook oude bestanden. Stel per GitHub Environment (`staging`/`production`) de variabelen `BASE_URL`, `HUGO_ENV`, `SSH_HOST`, `SSH_PORT` (standaard `22`), `SSH_USER`, `SSH_KNOWN_HOSTS` en `DEPLOY_PATH` in, plus het secret `SSH_PRIVATE_KEY`.

## Update-procedure

### Hugo (devcontainer + CI)

1. Pas de versie aan in:
   - `.devcontainer/Dockerfile` (`HUGO_VERSION`)
   - `.github/actions/setup-hugo/action.yml` (`hugo-version`)
2. Build + checks:
   - `hugo --minify`
   - `htmltest`

### Beautiful Hugo

In de devcontainer, met de gewenste versie in plaats van `v5.2.1`:

- `hugo mod get github.com/halogenica/beautifulhugo/v5@v5.2.1`
- `hugo mod tidy`
- `hugo --minify`
- `htmltest`

## Rollback

- Config/content fout: revert de commit(s) en push naar `main`.
- Deploy stoppen: disable de betreffende workflow (`CI & Staging` of de productieworkflow) in GitHub Actions.
- Terug naar vorige site: revert de wijzigingen en push naar `main` om staging opnieuw te deployen nadat `htmltest` geslaagd is. Start daarna de productieworkflow handmatig zodra `ci.yml` op `main` voor de revertcommit groen is.

## Troubleshooting

- Module download issues: `hugo mod clean` en daarna opnieuw `hugo --minify`.
- Verkeerde baseURL: check `baseURL` in `config/_default/hugo.toml` en de deploy build stap.
