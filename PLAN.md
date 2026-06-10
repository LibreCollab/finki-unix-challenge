# Plan: July Challenges, Discord OAuth, Leaderboard

## Context

This is a FastAPI + Solid.js + PostgreSQL platform where users solve Unix shell challenges. The goal is to:
1. Create 10 regular + 1 bonus challenge for July 2026, unlocked on a Wed/Sat schedule
2. Add a `challenges/schedule.json` config file driving that schedule
3. Add a `GET /schedule/current` endpoint returning the currently active challenge
4. Add Discord OAuth alongside existing GitHub OAuth
5. Add a leaderboard: first solver of each challenge gets 100 pts, second gets 99, ..., min 1 pt; `GET /leaderboard` returns top 100 users sorted by total points

---

## Part 1: The 11 Challenges

Challenge directories go in `challenges/{id}/challenge.yaml` + `tests/public/setup_N.sh` + `tests/public/solution_N.out`.

Runner container has: bash, coreutils, findutils, grep, gawk, sed, diffutils, jq, procps, tar, gzip.

**Challenges (progressively harder):**

| # | ID | Difficulty | Key skill |
|---|---|---|---|
| 1 | `count-words` | trivial | `wc -w` |
| 2 | `tail-lines` | easy | `tail -n` |
| 3 | `sort-numerically` | easy | `sort -n` |
| 4 | `grep-errors` | easy-medium | `grep` |
| 5 | `sum-numbers` | medium | `awk` sum |
| 6 | `csv-column` | medium | `awk -F,` / `cut -d,` |
| 7 | `sed-replace` | medium-hard | `sed 's/…/…/g'` |
| 8 | `find-by-extension` | hard | `find … -name "*.ext"` |
| 9 | `top-word-frequency` | hard | `sort \| uniq -c \| sort -rn \| head` |
| 10 | `ip-request-analysis` | very hard | multi-step awk/sort/uniq pipeline |
| 11 | `bonus-json-aggregate` | extreme | `jq group_by + map + add` |

Each challenge gets 3-5 test cases with deterministic setup and expected output.

**Schedule mapping (Wed/Sat, starting 2026-07-01):**

| Date | Day | Challenge |
|------|-----|-----------|
| Wed Jul 1 | Wednesday | count-words |
| Sat Jul 4 | Saturday | tail-lines |
| Wed Jul 8 | Wednesday | sort-numerically |
| Sat Jul 11 | Saturday | grep-errors |
| Wed Jul 15 | Wednesday | sum-numbers |
| Sat Jul 18 | Saturday | csv-column |
| Wed Jul 22 | Wednesday | sed-replace |
| Sat Jul 25 | Saturday | find-by-extension |
| Wed Jul 29 | Wednesday | top-word-frequency |
| Sat Aug 1 | Saturday | ip-request-analysis |
| Wed Aug 5 | Wednesday | bonus-json-aggregate |

---

## Part 2: Schedule Config File

**File:** `challenges/schedule.json`

```json
{
  "days": ["wednesday", "saturday"],
  "startDate": "2026-07-01",
  "challenges": [
    "count-words",
    "tail-lines",
    "sort-numerically",
    "grep-errors",
    "sum-numbers",
    "csv-column",
    "sed-replace",
    "find-by-extension",
    "top-word-frequency",
    "ip-request-analysis",
    "bonus-json-aggregate"
  ]
}
```

**Schedule logic** (new helper module `api/schedule.py`):

```python
def get_scheduled_dates(config) -> list[date]:
    """Walk forward from startDate, collecting dates that match config["days"]."""

def get_current_challenge_id(config, today: date) -> str | None:
    """Return the challenge ID for the most recent scheduled date <= today."""
```

---

## Part 3: New `GET /schedule/current` Endpoint

Added in `api/main.py`. Reads `challenges/schedule.json`, computes the current challenge based on today's date, loads the challenge yaml, and returns challenge details plus user progress state (if authenticated).

```json
{
  "challenge": {
    "id": "count-words",
    "title": "Count Words",
    "description": "...",
    "tags": [...],
    "available_from": "2026-07-01",
    "progress_state": "untouched"
  }
}
```

Returns `{"challenge": null}` if no challenge has unlocked yet.

---

## Part 4: Discord OAuth

### New env vars (add to `api/config.py` and `.env.example`)

```
DISCORD_CLIENT_ID=
DISCORD_CLIENT_SECRET=
DISCORD_CALLBACK_URL=http://localhost:8000/auth/discord/callback
```

### Generalize `upsert_user` in `database/db.py`

Rename `upsert_user` to `upsert_oauth_user(provider, provider_user_id, login, email, avatar_url)` and update the GitHub callback to use it. The `oauth_accounts` table already has a generic `provider` column - no migration needed.

### New endpoints in `api/main.py`

```
GET  /auth/discord           -> redirect to discord.com/api/oauth2/authorize
GET  /auth/discord/callback  -> exchange code, fetch user, upsert_oauth_user("discord", ...), set cookie
```

Discord OAuth scopes: `identify email`
Discord avatar URL format: `https://cdn.discordapp.com/avatars/{user_id}/{avatar_hash}.png`

### Frontend

Add a "Login with Discord" button alongside the existing GitHub button.

---

## Part 5: Leaderboard

### DB Migration: `alembic/versions/003_add_challenge_points.py`

```sql
CREATE TABLE challenge_points (
    id           UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id      UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    challenge_id VARCHAR(255) NOT NULL,
    rank         INTEGER NOT NULL,
    points       INTEGER NOT NULL,
    awarded_at   TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    UNIQUE (user_id, challenge_id)
);
CREATE INDEX idx_challenge_points_user_id      ON challenge_points(user_id);
CREATE INDEX idx_challenge_points_challenge_id ON challenge_points(challenge_id);
```

### Points Awarding in `database/db.py`

```python
async def award_challenge_points(user_id: str, challenge_id: str) -> int | None:
    """
    Awards points if user hasn't already earned them for this challenge.
    Uses serializable transaction to prevent rank collisions under concurrent submissions.
    Returns points awarded, or None if already awarded.
    Points formula: max(1, 101 - rank)  ->  rank 1 = 100 pts, rank 2 = 99 pts, ..., min 1 pt.
    """
```

### Trigger point award in `POST /submit` (`api/main.py`)

After `judge()` returns with `all_pass=True`, call `award_challenge_points`. Include `"points_awarded": <int_or_null>` in the response.

### Leaderboard endpoint

```
GET /leaderboard
```

Returns top 100 users sorted by total points descending:

```json
{
  "leaderboard": [
    {"rank": 1, "username": "alice", "profile_picture_url": "...", "total_points": 800},
    {"rank": 2, "username": "bob",   "profile_picture_url": "...", "total_points": 750}
  ]
}
```

SQL:
```sql
SELECT u.id, u.username, u.profile_picture_url,
       SUM(cp.points) AS total_points,
       RANK() OVER (ORDER BY SUM(cp.points) DESC) AS rank
FROM users u
JOIN challenge_points cp ON u.id = cp.user_id
GROUP BY u.id, u.username, u.profile_picture_url
ORDER BY total_points DESC
LIMIT 100
```

---

## Files to Create / Modify

**New files:**
- `challenges/schedule.json`
- `challenges/count-words/challenge.yaml` + `tests/public/`
- `challenges/tail-lines/challenge.yaml` + `tests/public/`
- `challenges/sort-numerically/challenge.yaml` + `tests/public/`
- `challenges/grep-errors/challenge.yaml` + `tests/public/`
- `challenges/sum-numbers/challenge.yaml` + `tests/public/`
- `challenges/csv-column/challenge.yaml` + `tests/public/`
- `challenges/sed-replace/challenge.yaml` + `tests/public/`
- `challenges/find-by-extension/challenge.yaml` + `tests/public/`
- `challenges/top-word-frequency/challenge.yaml` + `tests/public/`
- `challenges/ip-request-analysis/challenge.yaml` + `tests/public/`
- `challenges/bonus-json-aggregate/challenge.yaml` + `tests/public/`
- `api/schedule.py`
- `alembic/versions/003_add_challenge_points.py`

**Modified files:**
- `api/main.py` - add `/schedule/current`, `/auth/discord`, `/auth/discord/callback`, `/leaderboard`; update `/submit` to award points
- `api/config.py` - add Discord settings
- `database/db.py` - rename `upsert_user` -> `upsert_oauth_user`, add `award_challenge_points`, add `get_leaderboard`
- `.env.example` - add Discord env vars
- `web/src/` - Discord login button, leaderboard page

---

## Verification

1. `alembic upgrade head` - migration 003 applies cleanly
2. `GET /schedule/current` before Jul 1 returns `{"challenge": null}`
3. With mocked date Jul 3 (after Wed Jul 1) - returns `count-words` challenge
4. With mocked date Jul 5 (after Sat Jul 4) - returns `tail-lines` challenge
5. `POST /submit` correct answer for `count-words` - first solver gets `"points_awarded": 100`, second gets `99`
6. `GET /leaderboard` - returns users sorted by total_points DESC
7. GitHub OAuth still works after `upsert_user` rename
8. Discord OAuth: visit `/auth/discord`, complete flow, user created with `provider='discord'` in `oauth_accounts`
