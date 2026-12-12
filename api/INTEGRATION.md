# Integrationshinweise

[REST-Referenz](https://synpex.github.io/lab-protocol/rest/) · [WebSocket-Referenz](https://synpex.github.io/lab-protocol/websocket/) · [Lokale Vorschau und Validierung](README.md#lokal-prüfen-und-ansehen)

## Authentifizierung

Der Betreiber hinterlegt pro Team einen Key in `DIRECTORY_API_KEYS` (`team:key`, kommasepariert, mindestens 32 Zeichen je Key). Spielserver senden ihn als `X-API-Key` bei Registrierung, Heartbeat und Abmeldung. Clients brauchen keinen Key.

- Ungültiger Key: `401 INVALID_API_KEY`.
- Fremder Servereintrag: `403 SERVER_ACCESS_DENIED`.
- Heartbeat alle 10 Sekunden; bei `404` neu registrieren. Nach einem Verzeichnisserver-Neustart müssen sich alle Spielserver erneut anmelden.

[Verzeichnisserver starten](../README.md#lokal-starten)

## Umstieg auf 4.0.0

Betrifft nur den WebSocket-Vertrag; der REST-Vertrag bleibt bei 2.0.0.

- Schätze werden nur noch über ihre ID identifiziert: eine Ganzzahl von **0 bis 23** (`TreasureId`). Der Server sendet keine Schatznamen mehr; jeder Client ordnet der ID selbst Bild und Bezeichnung zu.
- Entfallen: `name` in `Tile.treasure`, `name` in `NEXT_TREASURE` und `treasureName` in `TREASURE_FOUND`. `Tile.treasure` ist jetzt `{ "id": 4 }`.
- Bei `remainingTreasureCount: 0` ist `treasureId` null; das Ziel ist die eigene `homePosition`.
- `START_GAME` kann neu auch mit `GAME_ALREADY_STARTED` abgelehnt werden: wenn bereits eine Partie läuft oder nach `GAME_OVER` noch die 15-Sekunden-Vorrangzeit für Revanche-Spieler läuft. Dasselbe gilt für `UPDATE_LOBBY_SETTINGS` während der Vorrangzeit.
- `CONNECT` ohne gültiges `identifierToken` während der Vorrangzeit wird mit `LOBBY_FULL` abgelehnt, weil die Plätze für die bisherigen Spieler reserviert sind. `GAME_ALREADY_STARTED` bekommt `CONNECT` weiterhin nur, wenn eine Partie läuft.

## Umstieg auf 3.0.0

Betrifft nur den WebSocket-Vertrag; der REST-Vertrag bleibt bei 2.0.0.

- `START_GAME` sendet keine Einstellungen mehr (`data: {}`); der Admin ändert sie vorher per `UPDATE_LOBBY_SETTINGS`, der Server bestätigt mit `LOBBY_SETTINGS`. Beide enthalten immer alle sechs Einstellungen. `INVALID_CONFIG` kommt nur noch dort, auch für `treasureCardCount` × `maxPlayers` über 24 und `maxPlayers` unter der Zahl der Lobby-Spieler.
- Zugablauf: Bonus aktivieren → schieben → ziehen. Jeder Zug beginnt in `WAITING_FOR_BONUS_USE`; dort aktiviert `USE_BONUS` mit leeren `params` höchstens einen Bonus, `PASS_MOVE` geht ohne Bonus weiter zu `WAITING_FOR_PUSH`.
- Aktive Boni: `PUSH_TWICE` erlaubt zwei `PUSH_TILE`; `PUSH_FIXED` ersetzt das Schieben per `USE_BONUS`; `BEAM` und `SWAP` ersetzen nach dem normalen Schieben das Ziehen per `USE_BONUS` und beenden den Zug.
- `CurrentTurnInfo` enthält neu `activeBonus` (null ohne Bonus) und `remainingPushes` (0–2).
- `BONUS_USED` kommt erst, wenn die Wirkung abgeschlossen ist; `details` enthält je Bonustyp unterschiedliche Felder, bei `PUSH_TWICE` beide Schübe in `pushes`.
- Neu: `UPDATE_LOBBY_SETTINGS`, `LOBBY_SETTINGS` und `ACHIEVEMENT_CATALOG`; `GAME_OVER.ranking` enthält Punkteaufschlüsselung und Verbindungsstatus.
- `GamePlayer` und `RankingEntry` enthalten `hasLeft`. Wer die Partie verlässt oder das Reconnect-Fenster verpasst, bleibt mit `hasLeft: true`, `isConnected: false` und `currentPosition: null` in `players` und in der Rangliste.
- `GAME_OVER.reason` ist auf `HOME_REACHED_ALL_TREASURES`, `TIME_UP` und `TOO_FEW_PLAYERS` festgelegt ([Diskussion #8](https://github.com/Synpex/lab-protocol/discussions/8)).
- `PLAYER_DISCONNECTED` kommt nur bei endgültigem Ausscheiden; `reason` ist auf `TIMEOUT`, `LEFT` und `PROTOCOL_VIOLATION` festgelegt ([Diskussion #8](https://github.com/Synpex/lab-protocol/discussions/8)). Ein vorübergehender Verbindungsabbruch wird nur per `PLAYER_UPDATED` mit `isConnected: false` gemeldet.
- `START_GAME` braucht mindestens zwei verbundene Spieler; Spieler, die gerade auf Reconnect warten, zählen nicht mit, sonst `NOT_ENOUGH_PLAYERS`. `LOBBY_STATE.canStart` ist entsprechend `false`.
- `boardSize.rows` und `boardSize.cols` sind auf ungerade Werte von 3 bis 15 begrenzt; rechteckige Spielfelder bleiben erlaubt, größere Werte lehnt der Server mit `INVALID_CONFIG` ab ([Diskussion #8](https://github.com/Synpex/lab-protocol/discussions/8)).

## Umstieg auf 2.0.0

- `ROTATE_SPARE_TILE` und `INVALID_ACTION` entfallen.
- `PUSH_TILE`, `PUSH_FIXED` und `board.lastPush` nutzen `rowIndex`, `columnIndex`, `direction` und `rotation` statt `rowOrColIndex`.
- Neue Phase: `WAITING_FOR_BONUS_USE`. `PASS_MOVE` überspringt hier die Bonusphase; in `WAITING_FOR_MOVE` beendet es den Zug.
- `BONUS_USED.details` enthält je Bonustyp unterschiedliche Felder.
- Schatz-IDs liegen zwischen 0 und 23. Bei `remainingTreasureCount: 0` sind `treasureId` und `name` null; das Ziel ist die eigene `homePosition`.

Felder, Bonusphasen und Beispiele stehen in der [WebSocket-Referenz](https://synpex.github.io/lab-protocol/websocket/). Die Vertragsversion ist unabhängig von `SERVER_INFO.serverVersion`; eine Versionsaushandlung ist nicht definiert.

## Achievement-Kennungen

Gesammelt aus [Diskussion #6](https://github.com/Synpex/lab-protocol/discussions/6). Jeder Server wählt seine Achievements selbst und sendet die konkreten Beschreibungen beim Spielstart per `ACHIEVEMENT_CATALOG`. Clients sollten für alle hier gelisteten Kennungen ein Icon vorbereiten.

| Kennung | Gruppe | Bedingung |
|---|---|---|
| `RUNNER` | 1, 6 | Most steps taken during the game |
| `KICKER` | 1 | Most opponent figures pushed off the board |
| `PUSHER` | 6 | Most pushes during the game, including bonus pushes |
| `TREASURE_HUNTER` | 1 | Most treasures reached |
| `BLOCKER` | 6 | Most opponent paths blocked during the game |
| `COLLECTOR` | 6 | Most bonuses collected during the game |
| `QUICK_STARTER` | 6 | First player to collect a treasure during the game |
| `MARATHONER` | 6 | Fifth consecutive game completed on the same server instance |
| `HAT_TRICK` | 6 | Third consecutive win on the same server instance |

## Stats-Liste (Kennzahlen)

Gesammelt aus [Diskussion #7](https://github.com/Synpex/lab-protocol/discussions/7). Jeder Server wählt seine Kennzahlen selbst; Punktarten stehen in `GAME_OVER.ranking[].scoreBreakdown`, `totalScore` direkt im Ranglisteneintrag, alle übrigen in `stats`. Clients sollten alle hier gelisteten Kennzahlen anzeigen können.

| Kennung | Gruppe | Bedeutung |
|---|---|---|
| `treasurePoints` | 1 | Punkte durch Schätze |
| `achievementPoints` | 1 | Punkte durch Achievements |
| `winnerBonusPoints` | – | Bonuspunkte für den ersten Spieler, der mit allen Schätzen ins Ziel kommt (Vorschlag aus #7) |
| `totalScore` | 6 | Gesamtpunktzahl aus Schätzen, Boni, Blockaden, Achievements und der Heimkehr mit allen Schätzen |
| `stepsTaken` | 1, 6 | Anzahl der zurückgelegten Schritte während der Partie |
| `tilesPushed` | 6 | Anzahl der Schiebevorgänge, einschließlich Bonus-Schiebungen |
| `blockedPaths` | 1 | Anzahl der Schübe, die einem Gegner den sonst erreichbaren Weg zu seinem aktuellen Schatz versperrt haben |
| `treasuresCollected` | 6 | Anzahl der eingesammelten Schätze während der Partie |
| `bonusesCollected` | 6 | Anzahl der eingesammelten Boni während der Partie |
| `pushedOpponents` | 1 | Vom Spielfeld geschobene Gegner |
| `treasuresPassed` | 1 | Anzahl der Schätze, auf denen der Spieler gestanden ist (Zählweise bei mehreren Wegen strittig) |

## Noch abzustimmen

Vor der Integration mit der Partnergruppe klären:

- Inventar: Auswahl, Reihenfolge, Kapazität und Kombination von Boni.
- Spielende: Weiterspielen nach erster Heimkehr und Ende ohne Sieger.
- Wertung: gemeinsame Punkte- und Achievement-Regeln.
- Wertelisten: Schatzmotive.

Die Verträge basieren auf den bereitgestellten Schnittstellen-PDFs und den Teamabstimmungen vom Oktober 2026. Für die Implementierung gelten die [OpenAPI](openapi.yaml) und [AsyncAPI](asyncapi.yaml).
