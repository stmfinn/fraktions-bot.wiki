# 1. Discord Developer Portal öffnen

### Öffne das Discord Developer Portal:

[Zum Portal](ttps://discord.com/developers/applications)

Erstelle anschließend eine neue Application.

# 2. Bot erstellen

**Öffne innerhalb der Application den Bereich:**

_Bot → Reset Token_

**Kopiere den Bot-Token und bewahre ihn sicher auf.**

**Der Bot-Token darf niemals veröffentlicht oder in GitHub hochgeladen werden.**

**Wenn der Token versehentlich veröffentlicht wurde, muss er sofort im Developer Portal zurückgesetzt werden.**

# 3. Server Members Intent aktivieren

**Unter:**

_Bot → Privileged Gateway Intents_

# muss mindestens folgender Intent aktiviert werden:

`Server Members Intent`

`Dieser wird benötigt, damit der Bot Discord-Mitglieder korrekt verwalten kann.`