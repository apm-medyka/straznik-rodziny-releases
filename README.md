# StrażnikRodziny — wydania aplikacji dziecka

Kanał auto-aktualizacji aplikacji dziecka („kleszcz").

- `latest.json` — manifest najnowszego wydania (versionCode, versionName, url, sha256, releaseNotes).
- `straznik-<versionCode>.apk` — plik instalacyjny danego wydania.

Aplikacja przy starcie porównuje swój `versionCode` z `latest.json` i proponuje
pobranie oraz instalację nowszej wersji (z weryfikacją sumy kontrolnej SHA-256).

Kod źródłowy aplikacji jest w prywatnym repozytorium właściciela.
