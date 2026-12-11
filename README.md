# NEON TOSS — Hall of Fame 🏆

Global top-15 rankings for the mobile puzzle game **NEON TOSS**, one table per mode
(Classic / Modern). The game reads [`leaderboard.json`](leaderboard.json) from this repository.

글로벌 명예의 전당 저장소입니다. 게임이 이 저장소의 `leaderboard.json`을 읽어 순위를 보여 줍니다.

## How a score gets here

1. When a run ends, the game files a score as an **issue** titled `[score] …` in this repository.
2. The [Hall of Fame workflow](.github/workflows/hall-of-fame.yml) validates it
   (initials, country, score range, integrity tag), merges it into `leaderboard.json`,
   keeps the best 15 per mode, comments the rank on the issue and closes it.
3. The game shows the new ranking about a minute later.

Entries are ordered by score, then by stage reached, then by who got there first.

## Data format

```json
{
  "updated": "2026-12-11T03:00:00.000Z",
  "classic": [{ "name": "ABC", "country": "KR", "score": 123456, "level": 17, "ts": 1765422000 }],
  "modern":  []
}
```

`level` is the stage number reached (1–60, shown in game as world-stage, e.g. 17 → 2-7).
`country` is an ISO 3166-1 alpha-2 code.

Please do not open score issues by hand — submissions without a valid integrity tag are rejected.
