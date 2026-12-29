# Anforderungsspezifikation & Code-Analyse: Kochen, Backup, Editor-UX & Sync-Transparenz

- **Status:** Entwurf (bereit für Review & Umsetzung auf Build-Rechner)
- **Datum:** 2026-12-29
- **Bezug:** [backlog.md](backlog.md), [vision.md](vision.md), [technical_specification.md](technical_specification.md), [requirements_recipe_sharing.md](requirements_recipe_sharing.md)
- **Umfang:** Neun abgestimmte Verbesserungen in kompakten Bausteinen:
  1. **Simpler Küchentimer** via Android `ACTION_SET_TIMER`
  2. **Vollständiges Offline-Backup & Snapshot-Restore** (ZIP inkl. Bilder, Grid, Einstellungen & Sync-Metadaten)
  3. **Kategorie-Übersicht anreichern** (Rezeptanzahl + Sortier-Umschalter)
  4. **Kamera-Aufnahme im Editor** (`ImageSource.camera` über `image_picker`)
  5. **Warnung bei ungespeicherten Änderungen** (`PopScope` im Editor)
  6. **Nicht-blockierender Duplikat-Hinweis** (case-insensitiv)
  7. **Ruhiger Sync-Status in den Einstellungen**
  8. **Offline-Bildcache in der Leseansicht** (`CachedNetworkImage`)
  9. **Listener-Smell in `Autocomplete` entfernen**

### Bewusste Nicht-Ziele (Out of Scope für v1)

- Eigener In-App-Countdown-Hintergrunddienst oder eigene Timer-Benachrichtigungen/Alarmtöne.
- Teil-Restore oder Merge-Modus beim Offline-Backup (es gibt bewusst nur *Alles ersetzen*).
- Nextcloud-Anmeldedaten/Tokens im Backup (die Verwaltung bleibt im Nextcloud Android Client).
- Globale Sync-Badges oder Benachrichtigungs-Punkte auf dem Hauptbildschirm.
- Automatisches Verschlüsseln von Backups.
- iOS-Integration (Fokus liegt auf Android, siehe `pubspec.yaml`).

---

## 1. Ist-Analyse der Codebasis

Alle Befunde beziehen sich auf den aktuellen Stand des Repositories:

| Bereich | Datei / Stelle | Aktueller Zustand |
|---|---|---|
| **RecipeViewScreen (Timer & Bilder)** | `lib/ui/recipe_view_screen.dart:146-170`, `261-272` | Zubereitungsschritte werden als reiner `Text(e.value)` gerendert; keine Erkennung von Zeitangaben. `_networkImage()` nutzt `Image.network` statt `CachedNetworkImage`. |
| **Android-Manifest & Intents** | `android/app/src/main/AndroidManifest.xml`, `MainActivity.kt` | Keine `SET_ALARM`-Permission und kein `<queries>`-Eintrag für `android.intent.action.SET_TIMER`. Noch keine `CAMERA`-Permission (für `ACTION_IMAGE_CAPTURE` via `image_picker` auch nicht nötig — siehe Abschnitt 2.4). |
| **SQLite-Schema** | `lib/data/recipe_database.dart:32-70`, `87-91`, `210-215` | Tabellen: `recipes` (`local_id`, `remote_id`, `name`, `category`, `json_data`, `image_path`, `sync_status`, `date_modified`, `remote_date_modified`), `grid_slots` (`position`, `recipe_id`), `pending_deletions` (`remote_id`). `getAllRecipes()` sortiert fest nach `name COLLATE NOCASE`. `getCategories()` liefert nur Namen ohne Anzahl. |
| **Kategorie-Liste** | `lib/ui/recipe_list_screen.dart:36-61`, `105-159` | Berechnet Kategorien lokal aus `provider.recipes` und sortiert sie alphabetisch; weder Zähler pro Kategorie noch Sortier-Umschalter in der Rezeptliste. |
| **Bildspeicher** | `lib/services/managed_recipe_image_store.dart`, `lib/services/recipe_image_cache.dart` | Zwei getrennte Verzeichnisse unter `<appDocs>`: `smag_local_images/` (manuelle/importierte Kopien) und `smag_images/<remoteId>.jpg` (Nextcloud-Cache). Absolute Pfade dürfen nicht unverändert in ein portables Backup wandern. |
| **App-Einstellungen** | `lib/state/settings_provider.dart:11-23` | Gespeichert in `SharedPreferences`: `smag_theme`, `smag_locale`, `smag_cookbook_folder_override`. Kein Zeitstempel für den letzten erfolgreichen Sync. |
| **RecipeEditScreen** | `lib/ui/recipe_edit_screen.dart:118-142`, `281-287`, `318-347` | `Autocomplete.fieldViewBuilder` ruft bei jedem Rebuild `controller.addListener(...)` auf (Zeile 132–134), obwohl `onChanged` (Zeile 139) bereits existiert. Bildauswahl bietet nur `ImageSource.gallery`. Kein `PopScope` bei ungespeicherten Änderungen. Keine Duplikat-Warnung beim Speichern. |
| **RecipeEditDraft** | `lib/ui/recipe_edit_draft.dart:6-88` | Hält alle editierbaren Felder als Strings; ideal als Basis für einen sauberen `hasChanges`-Vergleich zwischen Initialzustand und aktuellem Formularstand. |
| **Sync-Status** | `lib/ui/settings_screen.dart:52-92`, `lib/ui/sync_log_screen.dart:114-140`, `lib/data/recipe_database.dart:239-258` | `RecipeDatabase` besitzt bereits `getPendingUploads()` (`pendingUpload` + `localOnly`) und `getConflicts()`. `SettingsScreen` zeigt bisher weder den letzten Sync-Zeitpunkt noch offene Zähler an; `SyncLogScreen` persistiert keinen Zeitstempel nach Abschluss. |

---

## 2. Funktionale Anforderungen

### 2.1 Simpler Küchentimer (`ACTION_SET_TIMER`)

- **FR-TMR-01 (Erkennung von Zeitangaben):** Ein reiner, testbarer Parser (`RecipeTimerParser` in `lib/services/`) erkennt gängige deutsche und englische Zeitangaben in Zubereitungsschritten (`recipeInstructions`), z. B.:
  - `20 Min`, `20 Min.`, `20 Minuten`, `20 min`, `20 minutes`, `20m`
  - `1 Std`, `1 Std.`, `1 Stunde`, `2 Stunden`, `1 h`, `1 hour`, `2 hours`
  - `90 Sek`, `90 Sekunden`, `90 s`, `90 seconds`
  - Kombinierte Angaben wie `1 Std. 30 Min.` oder `1 h 15 min` (summiert in Sekunden)
  - Bereiche wie `15–20 Min.` (konservativ unterer Wert oder explizit dokumentierte Regel; Vorschlag: unterer Wert `15 Min.`, damit nichts anbrennt).
- **FR-TMR-02 (Unaufdringliche Darstellung):** In `RecipeViewScreen` werden erkannte Zeitangaben pro Schritt dezent als kleiner Chip/Pill (z. B. Timer-Icon + `20 min`) unter oder neben dem Schritttext angeboten — kein Popup, kein ständiges Blinken, kein Eingriff bei Schritten ohne Zeitangabe.
- **FR-TMR-03 (Übergabe an System-Uhr):** Tippen auf eine Zeitangabe startet einen Android-Intent `android.intent.action.SET_TIMER` mit:
  - `EXTRA_LENGTH`: Dauer in Sekunden (`int`, > 0)
  - `EXTRA_MESSAGE`: kurzer Kontext (z. B. Rezeptname, optional gekürzter Schrittanfang)
  - `EXTRA_SKIP_UI`: **`false`** — die System-Uhr öffnet sich vorausgefüllt, der Nutzer bestätigt mit einem Tipp.
- **FR-TMR-04 (Fallback bei fehlender Uhr-App):** Ist auf dem Gerät keine kompatible Uhr-App vorhanden oder schlägt der Intent fehl, zeigt SMAG eine kurze, verständliche Rückmeldung (`SnackBar` oder `showErrorDialog`), ohne zu crashen.
- **FR-TMR-05 (Android-Konfiguration):**
  - `AndroidManifest.xml`: `<uses-permission android:name="com.android.alarm.permission.SET_ALARM" />` und `<queries><intent><action android:name="android.intent.action.SET_TIMER" /></intent></queries>` (für Package Visibility ab Android 11 / API 30).
  - Übergabe über einen schlanken MethodChannel-Aufruf in `MainActivity.kt` (z. B. `setTimer(seconds, message)`), kein externes Plugin nötig.

---

### 2.2 Vollständiges Offline-Backup & Snapshot-Restore (ZIP)

- **FR-BKP-01 (Dateiformat & Struktur):** Standard-ZIP-Archiv (UTF-8, unverschlüsselt) mit Dateiname `smag-backup-YYYY-MM-DD.zip` (oder `.smag-backup`, intern identisches ZIP; Empfehlung: `.zip` für einfache Verständlichkeit im Dateimanager):
  - `backup.json` (Manifest im Root) mit:
    - `formatVersion`: `1`
    - `appVersion`: aktuelle App-Version (z. B. `2.0.0`)
    - `createdAt`: ISO-8601-UTC-Zeitstempel
    - `settings`: `{ "theme": "light|oledDark", "locale": "de|en", "cookbookFolderOverride": "..." }` (keine Nextcloud-Credentials/Tokens!)
    - `recipes`: Liste aller Rezepte mit:
      - `backupKey`: stabiler Schlüssel für die Referenzierung aus `grid` (z. B. `"r_1"`)
      - `recipe`: vollständiges `Recipe.toJson()` (inkl. `id` / `remoteId`, wenn vorhanden)
      - `syncStatus`: `localOnly | synced | pendingUpload | conflict`
      - `dateModified`: ISO-Zeitstempel
      - `remoteDateModified`: normalisierter Server-Zeitstempel
      - `imageFile`: relativer Archivpfad (z. B. `"images/r_1.jpg"`) oder `null`
      - `imageOrigin`: `"managed" | "cache" | "none"` (damit der Restore das Bild wieder in den passenden Speicher `smag_local_images/` bzw. `smag_images/<remoteId>.jpg` legt!)
    - `grid`: Liste der `grid_slots`-Einträge als `{ "position": 0, "backupKey": "r_1" | null }`
    - `pendingDeletions`: Liste der `remote_id`-Werte aus `pending_deletions` (optional leer `[]`)
  - `images/<backupKey>.<ext>`: eingebettete Rezeptbilder (`.jpg`, `.jpeg`, `.png`, `.webp`).
- **FR-BKP-02 (Kein Pfad-Leak):** Absolute Gerätepfade (`/data/...`, `smag_local_images/...`, `smag_images/...`) dürfen **nicht** in `backup.json` gespeichert werden.
- **FR-BKP-03 (Bildauflösung beim Export):** Nutzt denselben Resolver wie `.smag` (`localImagePath` → `RecipeImageCache.imagePath(remoteId)` → lokales `image`). Reine HTTP(S)-Bild-URLs bleiben unverändert als URL in `recipe.image` (kein Download).
- **FR-BKP-04 (Einstieg in `SettingsScreen`):** Eigener Bereich *„Datensicherung / Backup“* mit zwei klaren Aktionen:
  - *„Backup erstellen“* — erzeugt die ZIP-Datei unter `getTemporaryDirectory()` und bietet sie über das Share Sheet / Speichern-Dialog an.
  - *„Backup wiederherstellen“* — wählt eine Backup-ZIP-Datei per `file_picker` aus.
- **FR-BKP-05 (Restore-Semantik: *Alles ersetzen*):**
  - Es gibt bewusst **nur** den Modus *Alles ersetzen* (sauberer Snapshot-Restore).
  - Vor dem Überschreiben zeigt SMAG einen **expliziten Bestätigungsdialog** mit Zusammenfassung des Backups (Erstellungsdatum, Anzahl Rezepte, Anzahl Grid-Einträge, Hinweis dass alle aktuellen lokalen Daten ersetzt werden).
  - **Sync-Metadaten bleiben erhalten** (`remoteId`, `remoteDateModified`, `syncStatus`, `pendingDeletions`), damit ein anschließendes Verknüpfen mit demselben Nextcloud-Konto keine Duplikate oder HTTP-409-Fehler erzeugt.
  - Grid-Belegung (`grid_slots`) wird über `backupKey` → neue `local_id` sauber neu verknüpft.
  - Einstellungen (`theme`, `locale`, `cookbookFolderOverride`) werden über `SettingsProvider` übernommen und sofort angewendet.
- **FR-BKP-06 (Validierung & Atomizität beim Restore):**
  - Backup erst vollständig prüfen (`backup.json` vorhanden, `formatVersion <= 1`, Schema valide, Zip-Slip-Schutz, Größenlimits) und Bilder in ein temporäres Staging-Verzeichnis entpacken.
  - Erst nach erfolgreicher Validierung werden `recipes`, `grid_slots` und `pending_deletions` in **einer SQLite-Transaktion** ersetzt; danach werden die Bildverzeichnisse `smag_local_images/` und `smag_images/` aktualisiert und `RecipeProvider` / `GridProvider` / `SettingsProvider` neu geladen.
  - Schlägt die Validierung oder das Entpacken fehl, bleiben Bestandsdaten vollständig unangetastet und es erscheint `showErrorDialog()`.
- **FR-BKP-07 (Synergie mit `requirements_recipe_sharing.md`):** Nutzt dieselben Abhängigkeiten (`archive`, `share_plus`, `file_picker`) und denselben `RecipeImageResolver` wie das `.smag`-Paket.

---

### 2.3 Kategorie-Übersicht anreichern

- **FR-CAT-01 (Rezeptanzahl anzeigen):** In `RecipeListScreen._CategoryPicker` wird hinter jedem Kategorienamen (inkl. *„Alle Rezepte“*) dezent die zugehörige Anzahl angezeigt, z. B. `Hauptgerichte (12)` (oder rechtsbündig als ruhiger `bodySmall`-Counter in `onSurfaceVariant`).
- **FR-CAT-02 (Sortier-Umschalter in der Rezeptliste):** Innerhalb einer ausgewählten Kategorie (und bei *„Alle Rezepte“*) gibt es im `ListTile`-Header neben dem Zurück-Pfeil eine kompakte Sortier-Aktion (z. B. `Icons.sort` mit Menü/Toggle):
  - *Name (A–Z)* — case-insensitive (Standard, wie bisher)
  - *Zuletzt geändert* — absteigend nach `dateModified` (Rezepte ohne gültigen Zeitstempel landen am Ende, sekundär nach Name sortiert).
- **FR-CAT-03 (Swipe-Reihenfolge):** `peerRecipes` für `RecipeViewScreen` übernimmt exakt die aktuell sortierte Liste, damit Vor-/Zurück-Wischen zur sichtbaren Reihenfolge passt.
- **FR-CAT-04 (Persistenz):** Die gewählte Sortierung wird optional in `SharedPreferences` gemerkt (oder pro Session — im Zweifel leichtgewichtiger Key `smag_recipe_sort` in `SettingsProvider` / `SharedPreferences`).

---

### 2.4 Kamera-Aufnahme im Editor

- **FR-CAM-01 (Auswahldialog):** Der Bild-Auswahl-Button (`Icons.photo_library_outlined` / künftig `Icons.add_a_photo_outlined`) in `RecipeEditScreen` öffnet ein kurzes BottomSheet / Menü mit zwei Optionen:
  - *Foto aufnehmen* (`ImageSource.camera`)
  - *Aus Galerie wählen* (`ImageSource.gallery`)
- **FR-CAM-02 (Kein eigenes Kamera-UI, keine `CAMERA`-Permission):** `image_picker` delegiert an die System-Kamera-App (`ACTION_IMAGE_CAPTURE`). In `AndroidManifest.xml` wird **bewusst keine** `<uses-permission android:name="android.permission.CAMERA" />` hinzugefügt (Android blockiert sonst `ACTION_IMAGE_CAPTURE` bei fehlender Runtime-Permission, obwohl sie für den Intent nicht nötig ist).
- **FR-CAM-03 (Bildnormalisierung & Fehlerhandling):** Das aufgenommene Foto nutzt exakt denselben Pfad wie Galerie-Bilder (Zielgröße/Qualität & EXIF-/GPS-Stripping aus Backlog-Punkt 3). Abbruch durch den Nutzer wird still ignoriert; Fehler zeigen eine verständliche `SnackBar` / `showErrorDialog`.

---

### 2.5 Warnung bei ungespeicherten Änderungen

- **FR-EDT-01 (Dirty-Erkennung):** `RecipeEditScreen` vergleicht den aktuellen Formularstand (inkl. `prepTimeIso`, `cookTimeIso`, Bildpfad und allen Textfeldern) mit dem initialen Zustand beim Öffnen.
- **FR-EDT-02 (`PopScope`):** Gibt es ungespeicherte Änderungen, fängt `PopScope(canPop: !_isDirty || _saving)` die Zurück-Navigation (AppBar-Pfeil und System-Zurück-Geste) ab und zeigt einen kurzen Bestätigungsdialog (*„Änderungen verwerfen?“* mit *Weiter bearbeiten* / *Verwerfen*).
- **FR-EDT-03 (Kein Dialog beim Speichern oder unveränderten Rezept):** Wird unverändert zurückgegangen oder erfolgreich gespeichert, schließt der Editor sofort ohne Rückfrage.

---

### 2.6 Nicht-blockierender Duplikat-Hinweis

- **FR-DUP-01 (Vergleichsregel):** Case-insensitiver Vergleich auf `name.trim().toLowerCase()`. Beim Bearbeiten eines bestehenden Rezepts wird das eigene Rezept (`localId`) ausgeschlossen.
- **FR-DUP-02 (Verhalten beim Speichern):** Existiert bereits ein anderes Rezept mit demselben Namen, zeigt `RecipeEditScreen` beim Speichern einen kurzen Dialog mit Hinweis (inkl. Erwähnung einer möglichen Nextcloud-HTTP-409-Kollision) und zwei Optionen:
  - *Umbenennen* (zurück in den Editor)
  - *Trotzdem speichern* (nicht-blockierend)
- **FR-DUP-03 (Wiederverwendung beim Import):** Dieselbe Prüflogik (`RecipeProvider.findByName()` o. ä.) steht auch für URL-, Text- und künftige `.smag`-Importe bereit.

---

### 2.7 Ruhiger Sync-Status in den Einstellungen

- **FR-SYN-01 (Zeitstempel persistieren):** Nach jedem erfolgreichen Abschluss von `SyncLogScreen._runSync()` wird der UTC-Zeitstempel in `SharedPreferences` (z. B. `smag_last_sync_at` in `SettingsProvider`) gespeichert. Ein abgebrochener/fehlgeschlagener Sync überschreibt den letzten erfolgreichen Zeitstempel nicht.
- **FR-SYN-02 (Anzeige in `SettingsScreen`):** Innerhalb von `_SyncSection` (nur bei verknüpftem Konto, **kein** Badge im Hauptscreen) zeigt ein ruhiger Untertitel unter *„Jetzt synchronisieren“* bzw. als kompakter Info-Eintrag:
  - Letzter erfolgreicher Sync (lokal formatiertes Datum + Uhrzeit, oder *„Noch nie synchronisiert“*)
  - Bei offenen Änderungen: Anzahl (`localOnly` + `pendingUpload`), z. B. *„3 offene Änderungen“*
  - Bei Konflikten: Anzahl (`conflict`), z. B. *„1 Konflikt offen“*
- **FR-SYN-03 (Aktualisierung):** Nach Rückkehr aus `SyncLogScreen` aktualisieren sich Zähler und Zeitstempel sofort (nicht erst beim nächsten App-Start).

---

### 2.8 Offline-Bildcache in der Leseansicht

- **FR-IMG-CACHE-01:** `RecipeViewScreen._networkImage()` (`lib/ui/recipe_view_screen.dart:261-272`) verwendet `CachedNetworkImage` statt `Image.network` — konsistent mit `grid_screen.dart:439` und `recipe_summary_tile.dart:60`.
- **FR-IMG-CACHE-02:** Einmal geladene externe Rezeptbilder stehen damit beim Kochen auch offline zur Verfügung; Fehlerfall bleibt unauffällig (`SizedBox.shrink()`).

---

### 2.9 Listener-Smell in `Autocomplete` entfernen

- **FR-REF-01:** In `lib/ui/recipe_edit_screen.dart:132-134` wird der redundante `controller.addListener(...)`-Aufruf innerhalb von `fieldViewBuilder` entfernt. Die Synchronisierung mit `_categoryCtrl.text` erfolgt bereits sauber über `onChanged` (Zeile 139) und `onSelected` (Zeile 128).

---

## 3. Nicht-funktionale Anforderungen

- **NFR-SEC-01 (Backup-Sicherheit):** Zip-Slip-Schutz (nur `backup.json` im Root und `images/<filename>` ohne `..`, `\` oder führendes `/`), nur erlaubte Bildendungen (`.jpg`, `.jpeg`, `.png`, `.webp`).
- **NFR-SEC-02 (Backup-Limits):** Sinnvolle Obergrenzen beim Entpacken (z. B. max. 250 MB Gesamt-Archiv, max. 10 MB für `backup.json`, max. 15 MB pro Bilddatei), beim tatsächlichen Dekomprimieren geprüft.
- **NFR-PRIV-01 (Backup-Inhalt):** Keine Nextcloud-Zugangsdaten/Tokens und keine absoluten Gerätepfade im Backup; keine Netzwerkzugriffe beim Erstellen/Wiederherstellen.
- **NFR-DATA-01 (Restore-Sicherheit):** SQLite-Ersetzung in einer Transaktion; lokale Daten bleiben bei jedem Fehler vor dem Commit unverändert.
- **NFR-L10N-01 (Lokalisierung):** Alle neuen UI-Texte und Fehlermeldungen in `lib/l10n/app_de.arb` und `lib/l10n/app_en.arb`, anschließend `flutter gen-l10n`.
- **NFR-A11Y-01 (Ruhe & Bedienbarkeit):** Keine aufdringlichen Badges/Modals im Hauptscreen; Touch-Ziele für Timer-Chips und Sortier-Umschalter mindestens standardkonform (48 dp).

---

## 4. Vorgeschlagene Architektur & betroffene Dateien

| Baustein | Datei (neu / ändern) | Verantwortung |
|---|---|---|
| **Timer** | `lib/services/recipe_timer_parser.dart` *(neu)* | Regex-Extraktion von Zeitangaben (DE/EN, kombiniert, Bereiche) |
| **Timer** | `lib/services/system_timer_service.dart` *(neu)* | Dünner Wrapper für MethodChannel `setTimer(seconds, message)` |
| **Timer** | `android/app/src/main/kotlin/de/karoc/smagrecipe/MainActivity.kt` | Handler für `ACTION_SET_TIMER` (`EXTRA_SKIP_UI = false`) |
| **Timer** | `android/app/src/main/AndroidManifest.xml` | `SET_ALARM`-Permission + `<queries>` für `SET_TIMER` |
| **Backup** | `lib/services/smag_backup_service.dart` *(neu)* | ZIP-Export & validierter Snapshot-Restore (Manifest, Bilder, `grid_slots`, `pending_deletions`, Settings) |
| **Backup** | `lib/data/recipe_database.dart` | `replaceAllSnapshot(...)` in einer SQLite-Transaktion + Zähler-Query für Sync-Status (`getSyncCounts()`) |
| **Backup** | `lib/state/settings_provider.dart` | `lastSyncAt`, `restoreBackupSettings(...)`, optional `recipeSortOrder` |
| **Backup / Sync-Status** | `lib/ui/settings_screen.dart`, `lib/ui/sync_log_screen.dart` | Backup-Sektion + ruhige Sync-Status-Zeile; `lastSyncAt` nach erfolgreichem Sync setzen |
| **Kategorie / Sortierung** | `lib/ui/recipe_list_screen.dart` | Zähler in `_CategoryPicker` + Sortier-Umschalter (*Name* / *Zuletzt geändert*) |
| **Kamera / Dirty / Duplikat / Smell** | `lib/ui/recipe_edit_screen.dart`, `lib/ui/recipe_edit_draft.dart` | Bildquellen-Dialog (Kamera/Galerie), `PopScope` + Dirty-Check, Duplikat-Dialog, `Autocomplete`-Listener entfernen |
| **Duplikat** | `lib/state/recipe_provider.dart` | `findDuplicatesByName(name, {excludeLocalId})` + `getSyncCounts()` |
| **Offline-Bildcache** | `lib/ui/recipe_view_screen.dart` | `CachedNetworkImage` in `_networkImage()` + Timer-Chips |
| **L10n** | `lib/l10n/app_de.arb`, `lib/l10n/app_en.arb` | Neue Keys für alle oben genannten UI-Texte |

---

## 5. Empfohlene Umsetzungsreihenfolge

1. **Quick Wins (sehr geringes Risiko):**
   - `Autocomplete`-Listener entfernen
   - `CachedNetworkImage` in `RecipeViewScreen`
   - `PopScope` / Ungespeicherte-Änderungen-Warnung
   - Duplikat-Hinweis im Editor
   - Kamera-Option (`ImageSource.camera`) im Editor
2. **Kleine UX-Verbesserungen:**
   - Kategorie-Übersicht (Anzahl + Sortierung)
   - Ruhiger Sync-Status in den Einstellungen
3. **Mittelgroße Bausteine:**
   - Simpler Küchentimer (`RecipeTimerParser` + `ACTION_SET_TIMER`)
   - Vollständiges Offline-Backup & Snapshot-Restore (idealerweise zusammen mit oder direkt nach `.smag` aus [requirements_recipe_sharing.md](requirements_recipe_sharing.md), damit `archive`, `share_plus`, `file_picker` und `RecipeImageResolver` gemeinsam genutzt werden)

---

## 6. Testplan (automatisiert + manuell)

### Automatisierte Tests (`flutter test`)

- **Unit `test/services/recipe_timer_parser_test.dart`:** DE/EN-Einheiten, kombinierte Angaben (`1 Std. 30 Min.`), Bereiche (`15–20 Min.`), Schritte ohne Zeitangabe, Falschpositive vermeiden (z. B. `200 g`).
- **Unit `test/services/smag_backup_service_test.dart`:** Vollständiger Round-Trip (Rezepte inkl. Sync-Metadaten, Bilder aus beiden Speichern, `grid_slots`, `pending_deletions`, Settings); Ablehnung defekter ZIPs, Zip-Slip, unbekannter `formatVersion`, fehlendem `backup.json`; Bestandsdaten bleiben bei Fehler unverändert.
- **Unit/Widget `test/ui/recipe_list_screen_test.dart`:** Rezeptanzahl pro Kategorie inkl. *Alle Rezepte*; Sortierwechsel *Name A–Z* ↔ *zuletzt geändert* (inkl. leerer `dateModified`).
- **Widget `test/ui/recipe_edit_screen_test.dart`:** `PopScope` erscheint nur bei tatsächlichen Änderungen; Duplikat-Dialog ist nicht-blockierend und ignoriert das eigene Rezept beim Bearbeiten.
- **Widget `test/ui/settings_screen_test.dart`:** Anzeige von *Noch nie synchronisiert* vs. Zeitstempel sowie offenen Änderungen/Konflikten.

### Manuelle Tests auf Android-Gerät

- **Küchentimer:** Zeitangabe in Rezeptschritt antippen → System-Uhr öffnet sich vorausgefüllt mit korrekter Dauer und Bezeichnung; Verhalten testen, wenn App kurz pausiert wird.
- **Kamera:** Foto im Editor aufnehmen → wird korrekt orientiert, verkleinert & ohne EXIF gespeichert (in Kombination mit Backlog-Punkt 3).
- **Backup & Restore:** Backup erstellen → lokal etwas löschen/ändern → Restore ausführen → Rezepte, Bilder, Grid, Theme & Sprache sind vollständig wiederhergestellt; anschließender Nextcloud-Sync erzeugt keine Duplikate.
