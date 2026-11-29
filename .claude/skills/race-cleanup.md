---
name: race-cleanup
description: Renndaten aufräumen (Ticker, Rennbericht, aktives Rennen, Redis-Cache). Aktivieren mit /race-cleanup oder /race-cleanup <slug>
user_invocable: true
---

# Race Cleanup

Löscht Renndaten aus Turso und invalidiert den Redis-Cache.

## Workflow

### 1. Argumente parsen

- **Mit Argument** (`/race-cleanup reitnau-2026`): Direkt diesen Race-Slug verwenden
- **Ohne Argument** (`/race-cleanup`): Alle Rennen mit Daten auflisten und den User fragen welches aufgeräumt werden soll

### 2. Daten anzeigen

Bevor etwas gelöscht wird, zeige dem User was vorhanden ist:

```
Rennen: reitnau-2026
- Ticker-Nachrichten: X
- Rennbericht: Ja/Nein
- Aktives Rennen: Ja/Nein
```

Frage den User was gelöscht werden soll:
- **Alles** (Ticker + Rennbericht + aktives Rennen)
- **Nur Ticker-Nachrichten**
- **Nur Rennbericht**

### 3. Löschen

Verwende dieses Script-Pattern um Turso-Queries auszuführen:

```bash
export $(grep -E '^(TURSO_DATABASE_URL|TURSO_AUTH_TOKEN)=' .env.local | xargs) && node -e "
const { createClient } = require('@libsql/client');
const turso = createClient({ url: process.env.TURSO_DATABASE_URL, authToken: process.env.TURSO_AUTH_TOKEN });
// ... query here
"
```

Mögliche Aktionen:

- **Ticker löschen**: `DELETE FROM ticker_messages WHERE race_id = ?`
- **Rennbericht löschen**: `DELETE FROM race_summaries WHERE race_id = ?`
- **Aktives Rennen zurücksetzen**: `DELETE FROM active_race WHERE race_id = ?`

### 4. Redis-Cache invalidieren

Nach jeder Löschung den Redis-Cache leeren:

```bash
export $(grep -E '^(UPSTASH_REDIS_REST_URL|UPSTASH_REDIS_REST_TOKEN)=' .env.local | xargs) && curl -s -X POST "$UPSTASH_REDIS_REST_URL/DEL/ticker:response" -H "Authorization: Bearer $UPSTASH_REDIS_REST_TOKEN"
```

### 5. Bestätigung

Zeige eine Zusammenfassung was gelöscht wurde.

### Hilfsbefehle

Um alle Rennen mit Daten aufzulisten:

```sql
SELECT race_id, COUNT(*) as msg_count FROM ticker_messages GROUP BY race_id
SELECT race_id FROM race_summaries
SELECT race_id FROM active_race
```
