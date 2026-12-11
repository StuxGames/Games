<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://global.media.stux.games/logo-light.png"><source media="(prefers-color-scheme: light)" srcset="https://global.media.stux.games/logo-dark.png"><img src="https://global.media.stux.games/logo-dark.png" height="100" alt="Stux.Games Logo"></picture>
</p>

# Stux.Games Games

### *Every Stux.Games game, in one lobby.*

> **games.stux.games has moved**: its home page opens the [Stux.Games Arcade](https://arcade.stux.games), and everything else is on [stux.games](https://stux.games) (repo StuxGames/Website, private).
> Since v26.12.11-2 every page here redirects to the same page on stux.games (since v26.12.11-3 the home page goes
> to the arcade at arcade.stux.games, `/legal/...` to the same legal page, `/changelog(s)` to `/changelog`, and any other address to the same
> path there). The games list now lives in the website's `includes/games.php`. The rest of this README describes the
> site as it was.

[Stux.Games Games](https://games.stux.games) is a small, static, no-build-step website that
lists every Stux.Games game and the open-source server tools behind them, and links out to each
one's repository and page. It's built the same way as the other Stux.Group listing sites, in
Stux.Games gold, with a games twist: a pixel-dot grid and CRT scanlines behind the page, a blinking
PRESS START, and cartridge-notched cards.

- Plain HTML, CSS and JavaScript: no framework, no bundler, no dependencies to install
- Dark and light themes, following your system preference, with the matching Stux.Games logo for each
- **Live status** on cards, read from [status.stux.games](https://status.stux.games)
  (`StuxGames/Status`, powered by [GitHup](https://githup.stux.group)), and in the hero's eyebrow, which
  shows the overall status (All operational, Degraded, Partial outage or Major outage) and links to the status page
- **Seasonal overlays** from [SeasonalOverlaysLibrary](https://seasonaloverlayslibrary.stuxapis.net)
  (StuxAPIs): today's preset plays once per visit (never with reduced motion), and the hero button replays it
- Deployed to [GitHub Pages](https://pages.github.com/) by `.github/workflows/pages.yml`
- No accounts, no ads, no cookies, no tracking scripts

---

## Games listed here

| Game or tool | What it is | Page | Repo |
|---|---|---|---|
| Stux.Games | The studio itself: games and the open-source tools behind them | [stux.games](https://stux.games) | private |
| Stux.Games Status | Live status and uptime history of Stux.Games and its sites | [status.stux.games](https://status.stux.games) | [StuxGames/Status](https://github.com/StuxGames/Status) |
| Purrxel Parade | A cosy snake-cat puzzle game: feed the cats, clear the pixel art. Free in your browser | [parade.purrxel.net](https://parade.purrxel.net) | private |
| Purruddle | A cosy puzzle game about a cat that's a liquid (Coming soon) | [gamepage.stux.games](https://gamepage.stux.games) | private |
| Flappie Race | Multiplayer flappy-style racing game, built in Godot (Coming soon) | [gamepage.stux.games](https://gamepage.stux.games) | [StuxGames/FlappieRace](https://github.com/StuxGames/FlappieRace) |
| MultiPong | Pong rebuilt for playing other people online (Coming soon) | [gamepage.stux.games](https://gamepage.stux.games) | [StuxGames/MultiPong](https://github.com/StuxGames/MultiPong) |
| Stux.Games Gamepage | The placeholder page a game shows until its own page is built (Template) | [gamepage.stux.games](https://gamepage.stux.games) | [StuxGames/gamepage](https://github.com/StuxGames/gamepage) |
| GameServerList | Game server list API for in-game server browsers (Rust, Axum) | - | [StuxGames/GameServerList](https://github.com/StuxGames/GameServerList) |
| GameServerManager | Game server manager API, one Docker container per server (Python, FastAPI) | - | [StuxGames/GameServerManager](https://github.com/StuxGames/GameServerManager) |
| FlappieRaceBackend | Flappie Race's server list, server manager, Watchtower and Nginx proxy, via Docker Compose | - | [StuxGames/FlappieRaceBackend](https://github.com/StuxGames/FlappieRaceBackend) |

This table (and the matching cards on the site) is the source of truth for what's listed. Update
both together when a game or tool is added, retired or renamed. Each card shows one badge above its
description: Discontinued, Template, Maintenance or Coming soon (from `data-state`, in that order
of precedence), otherwise a live Online / Degraded / Offline badge when it has a `data-monitor`
(`stux-games:<slug>`) matching a monitor slug in `StuxGames/Status`'s `.githup.yml`.

## Local development

```
./dev-server.sh          # http://127.0.0.1:8080, DEV_MODE forced on
./dev-server.sh 3000 --no-dev-mode
./dev-server.sh --lan    # also reachable from phones on your network
```

On Windows, use `dev-server.bat` instead. No `npm install` needed: the dev server is a single
dependency-free Node script (`dev-server.js`); Node just needs to be installed. `--lan` prints
the addresses to open on the other device. See
[CONTRIBUTING.md](CONTRIBUTING.md) for more.

## Versioning

This project uses [Date Versioning](https://datevers.ing): each release is numbered by its UTC release date as `YY.MM.DD` (for example `26.10.23`), with `-1`, `-2`… for later releases the same day. See [CHANGELOG.md](CHANGELOG.md) for what changed in each release and [CONTRIBUTING.md](CONTRIBUTING.md) for the release steps. Pushing the `vYY.MM.DD` tag makes the release workflow publish a GitHub Release from the matching changelog section.

Releases are made on the `test` branch, go to `staging` through a pull request, and go live when the pull request from `staging` into `main` is merged; see [CONTRIBUTING.md](CONTRIBUTING.md#branches-and-going-live).

## License

&copy; 2026 Stux.Group. All rights reserved. This repository is not licensed for reuse or
redistribution. Lato and Oxanium (`assets/fonts/`) are under the SIL Open Font License.

---

*Built & Maintained by <picture><source media="(prefers-color-scheme: dark)" srcset="https://global.media.stux.games/icon-light.png"><source media="(prefers-color-scheme: light)" srcset="https://global.media.stux.games/icon-dark.png"><img src="https://global.media.stux.games/icon-dark.png" height="14" alt="Stux.Games" valign="middle"></picture> [Stux.Games](https://github.com/StuxGames), Hosted by <img src="https://github.com/Stuxedo.png" height="14" alt="Stuxedo" valign="middle"> [Stuxedo](https://stuxedo.com).
Stux.Games is a part of the <picture><source media="(prefers-color-scheme: dark)" srcset="https://global.media.stux.group/icon-light.png"><source media="(prefers-color-scheme: light)" srcset="https://global.media.stux.group/icon-dark.png"><img src="https://global.media.stux.group/icon-dark.png" height="14" alt="Stux.Group" valign="middle"></picture> Stux.Group brand of businesses.*
