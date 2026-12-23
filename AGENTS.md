# AGENTS.md – LumenHut

Desktop-App, die Web-Performance in Chromium, Firefox und WebKit misst, .NET 10 und Avalonia 12. Bedienung und Datenschutz stehen in der [README.md](README.md), Aufbau und Entscheidungen in [docs/TECHNIK.md](docs/TECHNIK.md).

## Befehle

```bash
dotnet restore LumenHut.slnx
dotnet build LumenHut.slnx -warnaserror
dotnet test --filter "Category!=Integration"                          # ohne Netz und Browser
LC_ALL=en_US.UTF-8 dotnet test --filter "Category!=Integration"       # findet Abhängigkeiten von der Systemsprache
dotnet test                                                           # auch Integrationstests, braucht Netz und Playwright-Browser
dotnet run --project LumenHut
```

Die beiden schnellen Testläufe vor jedem Push lokal ausführen, denn ein Push startet keine CI.

## CI

- Pull Requests bauen und testen auf Linux. Reine Markdown-Änderungen überspringt die CI.
- Windows, macOS, der Single-File-Publish und die Integrationstests laufen nur von Hand: `gh workflow run ci.yml --ref <branch>`.

## Issues und Pull Requests

- Dieses Repo ist öffentlich. Alles in Issues, Pull Requests, Commits und Branch-Namen ist für jeden lesbar.
- Sicherheitslücken nie als Issue melden, sondern wie in [SECURITY.md](SECURITY.md) beschrieben.
- Vor der Arbeit die offenen Issues lesen: `gh issue list`.
- Neue Mängel als Issue anlegen, eines je Mangel: was nicht geht, wie man es nachstellt, wann es erledigt ist. Vorher prüfen, ob es das Issue schon gibt.
- Nie auf `main` arbeiten, sondern auf `feature/<kurz>` oder `fix/<kurz>`, und einen Pull Request öffnen.
- Im Text des Pull Requests `Fixes #<Nummer>` angeben. Beim Merge nach `main` schließt sich das Issue dann von selbst.
- Den Merge entscheidet der Eigentümer.
- Keine Secrets, Kundendaten oder personenbezogenen Daten, auch nicht in Beispieldateien.
