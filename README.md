# Dungeons Guide resources

Small configuration values the Dungeons Guide mod reads at runtime, served as static files by
Cloudflare Pages at `https://resources.dungeons.guide/<file>`. Edit a file and push: Pages deploys
it in about a minute, and players pick it up within the cache time (`_headers`: 60 seconds).

| File | What it is |
|---|---|
| `bonus-score.txt` | Extra points added to the dungeon score estimate (a whole number). |
| `trivia-answers.json` | Trivia (quiz room) answers: lowercase question → answer, several answers comma-separated; number answers match any option containing the number, `$year` becomes the current SkyBlock year. |

Keep files small and plain; anything that needs logic or per-player data belongs in the DG API.

Cloudflare Pages: connect this repo, no build command, build output directory `/`, custom domain
`resources.dungeons.guide`.
