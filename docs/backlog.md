# Backlog

Sammlung geplanter Ideen und Features für SMAG, die später umgesetzt werden.

> Vollständige Anforderungsspezifikation & tiefe Code-Analyse zu den Punkten 1–3:
> [requirements_recipe_sharing.md](requirements_recipe_sharing.md)
>
> Ausgearbeitete Spezifikation zu den Punkten 4–12:
> [requirements_ux_and_backup.md](requirements_ux_and_backup.md)

---

## 1. Rezepte als `.smag`-Datei teilen & importieren (z. B. via Telegram)

- **Status:** Konzept festgelegt (Umsetzung offen)
- **Ziel:** Ein einzelnes Rezept vollständig (Metadaten, Zutaten, Anleitung und idealerweise Bild) als einzelne `.smag`-Datei exportieren, per Messenger (z. B. Telegram, Signal, E-Mail) versenden und in SMAG wieder sauber importieren können.
- **Fit zur Vision:** Passt sehr gut zu *Local-First*, *Data Sovereignty* und *Quiet Software* — kein Account, keine Cloud-Freigabe, kein Tracking nötig.

### Festgelegtes Dateiformat: `.smag` (ZIP-Paket)

- **Dateiendung:** `.smag` (intern ein normales ZIP-Archiv)
- **Inhalt:**
  - `recipe.json` — standardkonformes Nextcloud-Cookbook-/schema.org-`Recipe`-JSON (ohne `id`/`remoteId`, ohne lokale Dateipfade).
  - `full.jpg` (optional, oder `.png`/`.webp`) — eingebettetes Rezeptbild.
- **Bewusst nicht im Archiv:** Keine zusätzliche `recipe.txt` / `recipe.md`. Für Empfänger ohne SMAG gibt es stattdessen eine separate „Als Text teilen“-Funktion (siehe Abschnitt 2).
- **Vorteile:** Bild bleibt offline erhalten, kein Base64-Overhead (+33 %), JSON bleibt sauber und entspricht direkt der Nextcloud-Cookbook-Ordnerstruktur (`recipe.json` + `full.jpg`).
- **Hinweis für Telegram/Android:** Telegram versendet `.smag` problemlos als Dokument; bei `ACTION_SEND` / `ACTION_VIEW` müssen generische MIME-Types wie `application/octet-stream` berücksichtigt werden.

### Technische Hinweise (aus aktuellem Stand der Codebasis)

- **Bildquelle beim Export auflösen** (Priorität):
  1. `recipe.localImagePath` (verwaltete Kopie in `smag_local_images/`, siehe `lib/services/managed_recipe_image_store.dart`)
  2. `RecipeImageCache.imagePath(remoteId)` (`smag_images/<remoteId>.jpg`, siehe `lib/services/recipe_image_cache.dart`)
  3. Externe HTTP(S)-`image`-URL → bleibt als URL in `recipe.json` (kein Download/Einbetten)
- **Export bereinigen:**
  - `id` (`remoteId`) entfernen, damit beim Empfänger keine ID-Kollision mit dessen Nextcloud entsteht.
  - Interne/relative Nextcloud-Bildreferenzen nicht unverändert exportieren, sondern auf die mitgepackte Bilddatei verweisen (bzw. bei fehlendem Bild leer lassen).
  - Keine separate Verkleinerung beim Teilen nötig — Bilder werden generell bereits beim Speichern auf ein sinnvolles Maß verkleinert (siehe Abschnitt 3).
- **Import-Verhalten:**
  - Immer als neues Rezept mit `SyncStatus.localOnly` und `remoteId = null` anlegen.
  - Mitgepacktes Bild über `ManagedRecipeImageStore.persist()` speichern — damit funktioniert auch ein späterer Nextcloud-Sync automatisch über den bestehenden Staging-Upload.
  - **Namenskollision beachten:** Nextcloud Cookbook liefert bei identischem Rezeptnamen HTTP 409 (`docs/technical_specification.md`). Beim Import am besten Vorschau/Editor anzeigen oder vorab auf doppelte Namen hinweisen.
  - **Validierung & Sicherheit:** Keine Path-Traversal-Einträge (`../`) entpacken, Dateigrößenlimit prüfen, nur erlaubte Bildendungen (`.jpg`, `.jpeg`, `.png`, `.webp`) akzeptieren.
- **Android-Integration:**
  - Aktuell verarbeitet `android/app/src/main/kotlin/de/karoc/smagrecipe/MainActivity.kt` nur `ACTION_SEND` mit `text/plain` (URL-Import).
  - Für empfangene Dateien (z. B. aus Telegram) müssen `ACTION_VIEW` und/oder `ACTION_SEND` für Dateien über `ContentResolver` (`content://`-URI) ergänzt werden.
  - Zusätzlich empfiehlt sich ein klassischer „Datei importieren“-Button im `ImportScreen` als Fallback (falls ein Messenger/Dateimanager das Intent nicht sauber durchreicht).
- **Mögliche neue Abhängigkeiten** (noch nicht in `pubspec.yaml`):
  - `share_plus` (Teilen über Android Share Sheet)
  - `archive` (ZIP erstellen/entpacken in reinem Dart)
  - `file_picker` (optional, für manuellen Datei-Import im `ImportScreen`)

---

## 2. Rezept als Text teilen (separat)

- **Status:** Idee (niedrigere Priorität / unabhängig von `.smag`)
- **Ziel:** Ein Rezept als sauber formatierten Klartext (Titel, Portionen/Zeiten, Zutaten, Anleitung, ggf. Quell-URL) über das Share Sheet teilen, damit Empfänger ohne SMAG es direkt in Telegram o. Ä. lesen können.
- **Umsetzungsidee:** Kleiner Formatter-Service in `lib/services/` + zweite Aktion neben *„Als `.smag` teilen“* (z. B. via `share_plus`).

---

## 3. Bilder beim Speichern generell verkleinern

- **Status:** Konzept festgelegt (Umsetzung offen)
- **Ziel:** Rezeptbilder bereits beim Speichern auf **max. 1200 px** längste Seite verkleinern, als JPEG speichern und **sämtliche Bild-Metadaten (EXIF/GPS/Kamera/XMP) entfernen** — Orientierung wird vorher eingebrannt. Spart Speicherplatz, schützt Privatsphäre, beschleunigt Nextcloud-Sync und macht `.smag`-Dateien direkt kompakt.
- **Aktueller Stand in der Codebasis:**
  - `lib/ui/recipe_edit_screen.dart:282` ruft aktuell `_imagePicker.pickImage(source: ImageSource.gallery)` **ohne** `maxWidth`, `maxHeight` oder `imageQuality` auf.
  - `lib/services/managed_recipe_image_store.dart` kopiert die Quelldatei aktuell unverändert (`source.copy(targetPath)`).
- **Offene Details für die Umsetzung:**
  - JPEG-Qualität bestätigen (Vorschlag: ~82 %).
  - Entscheiden, ob `SyncService._downloadImage()` Server-Bilder ebenfalls direkt normalisiert (Größe + Metadaten-Stripping) oder nur lokal gespeicherte Bilder.
  - Bestandsbilder (bereits gespeicherte Fotos oder aus Nextcloud gecachte Bilder) bleiben vorerst unverändert.

---

## 4. Simpler Küchentimer (System-Uhr-Intent)

- **Status:** Konzept festgelegt (Umsetzung offen)
- **Ziel:** Erkannte Zeitangaben in Zubereitungsschritten (z. B. `20 Min.`, `1 Std. 30 Min.`) antippbar machen und per Android `ACTION_SET_TIMER` direkt an die System-Uhr übergeben (`EXTRA_SKIP_UI = false`, vorausgefüllt mit Dauer & Rezeptname).
- **Details & Android-Hinweise:** Siehe [requirements_ux_and_backup.md](requirements_ux_and_backup.md#21-simpler-küchentimer-action_set_timer) (`SET_ALARM`-Permission + `<queries>`-Eintrag).

---

## 5. Vollständiges Offline-Backup & Snapshot-Restore (ZIP)

- **Status:** Konzept festgelegt (Umsetzung offen)
- **Ziel:** Alle Rezepte (inkl. Bilder & Sync-Metadaten `remoteId`, `remoteDateModified`, `syncStatus`), `grid_slots`, `pending_deletions` sowie App-Einstellungen (Theme, Sprache, Cookbook-Override — ohne Zugangsdaten) als ZIP sichern und per *Alles ersetzen*-Restore wiederherstellen.
- **Details:** Siehe [requirements_ux_and_backup.md](requirements_ux_and_backup.md#22-vollständiges-offline-backup--snapshot-restore-zip). Nutzt dieselben Pakete (`archive`, `share_plus`, `file_picker`) wie `.smag`.

---

## 6. Kategorie-Übersicht anreichern (Anzahl + Sortierung)

- **Status:** Konzept festgelegt (Umsetzung offen)
- **Ziel:** In `RecipeListScreen` die Rezeptanzahl dezent hinter jeder Kategorie anzeigen (inkl. *Alle Rezepte*) und in der Rezeptliste einen Sortier-Umschalter (*Name A–Z* vs. *Zuletzt geändert*) anbieten.
- **Details:** Siehe [requirements_ux_and_backup.md](requirements_ux_and_backup.md#23-kategorie-übersicht-anreichern).

---

## 7. Kamera-Aufnahme im Editor

- **Status:** Konzept festgelegt (Umsetzung offen)
- **Ziel:** Neben der Galerie auch *Foto aufnehmen* (`ImageSource.camera`) über das bereits eingebundene `image_picker` anbieten. Delegiert an die System-Kamera-App (keine `CAMERA`-Permission im Manifest nötig); Bildverkleinerung/EXIF-Bereinigung aus Punkt 3 greift automatisch.
- **Details:** Siehe [requirements_ux_and_backup.md](requirements_ux_and_backup.md#24-kamera-aufnahme-im-editor).

---

## 8. Warnung bei ungespeicherten Änderungen

- **Status:** Konzept festgelegt (Umsetzung offen)
- **Ziel:** Im `RecipeEditScreen` per `PopScope` vor dem Verwerfen nachfragen, sobald sich der Formularstand vom Ausgangsrezept unterscheidet.
- **Details:** Siehe [requirements_ux_and_backup.md](requirements_ux_and_backup.md#25-warnung-bei-ungespeicherten-änderungen).

---

## 9. Nicht-blockierender Duplikat-Hinweis

- **Status:** Konzept festgelegt (Umsetzung offen)
- **Ziel:** Beim Speichern (und Importieren) case-insensitiv auf identische Rezeptnamen prüfen und einen nicht-blockierenden Hinweis anzeigen (*Umbenennen* / *Trotzdem speichern*) — schützt lokal und vor Nextcloud-HTTP-409.
- **Details:** Siehe [requirements_ux_and_backup.md](requirements_ux_and_backup.md#26-nicht-blockierender-duplikat-hinweis).

---

## 10. Ruhiger Sync-Status in den Einstellungen

- **Status:** Konzept festgelegt (Umsetzung offen)
- **Ziel:** In `SettingsScreen` unter *Sync Management* (ohne Badge im Hauptscreen) den letzten erfolgreichen Sync-Zeitpunkt sowie die Anzahl offener Änderungen (`localOnly` + `pendingUpload`) und ungelöster Konflikte anzeigen.
- **Details:** Siehe [requirements_ux_and_backup.md](requirements_ux_and_backup.md#27-ruhiger-sync-status-in-den-einstellungen).

---

## 11. Offline-Bildcache in der Leseansicht

- **Status:** Konzept festgelegt (Umsetzung offen)
- **Ziel:** In `RecipeViewScreen._networkImage()` `Image.network` durch `CachedNetworkImage` ersetzen (konsistent mit Grid und Thumbnail-Liste).
- **Details:** Siehe [requirements_ux_and_backup.md](requirements_ux_and_backup.md#28-offline-bildcache-in-der-leseansicht).

---

## 12. Redundanten Listener in `Autocomplete` entfernen

- **Status:** Code-Smell / Quick Fix
- **Ziel:** In `lib/ui/recipe_edit_screen.dart:132-134` den bei jedem Rebuild neu registrierten `controller.addListener(...)` im `fieldViewBuilder` entfernen (`onChanged` und `onSelected` reichen aus).
- **Details:** Siehe [requirements_ux_and_backup.md](requirements_ux_and_backup.md#29-listener-smell-in-autocomplete-entfernen).
