# Anforderungsspezifikation & Code-Analyse: Rezept-Teilen (`.smag`), Text-Export und Bildverkleinerung

- **Status:** Entwurf (bereit für Review & Umsetzung auf Build-Rechner)
- **Datum:** 2026-12-25
- **Bezug:** [backlog.md](backlog.md), [vision.md](vision.md), [technical_specification.md](technical_specification.md)
- **Umfang:** Drei gekoppelte Teilbereiche:
  1. **`.smag`-Paket:** Vollständiges Rezept inkl. Bild exportieren, teilen (z. B. via Telegram) und wieder importieren.
  2. **Als Text teilen:** Separate Klartext-Exportfunktion für Empfänger ohne SMAG.
  3. **Bildverkleinerung beim Speichern:** Einheitliche Größen-/Qualitätsbegrenzung für gespeicherte Rezeptbilder, sodass `.smag`, lokaler Speicher und Nextcloud-Sync automatisch profitieren.

### Bewusste Nicht-Ziele (Out of Scope für v1)

- Mehrere Rezepte bzw. ganze Kochbücher in einer Datei exportieren (Backup/Bulk-Export).
- Verschlüsselung, Signaturen oder Cloud-Share-Links.
- Eine zusätzliche menschenlesbare Datei (`recipe.txt` / `recipe.md`) im `.smag`-Archiv (dafür gibt es den separaten Text-Export).
- Änderung am Nextcloud Cookbook Plugin.
- iOS-Integration (`pubspec.yaml` hat `ios: false` für Icons; der Fokus der App liegt auf Android).

---

## 1. Tiefe Ist-Analyse der Codebasis

Die folgenden Befunde stammen direkt aus dem aktuellen Stand des Repositories und beeinflussen das Design maßgeblich.

### 1.1 Zwei getrennte Bildspeicher + Bug beim Bearbeiten gesyncter Rezepte

| Speicher | Service | Pfad | Verwendung |
|---|---|---|---|
| Verwaltete lokale Bilder | `FileManagedRecipeImageStore` (`lib/services/managed_recipe_image_store.dart:59`) | `<appDocs>/smag_local_images/<microseconds>.<ext>` | Manuell gewählte Galerie-Bilder |
| Nextcloud-Bildcache | `FileRecipeImageCache` (`lib/services/recipe_image_cache.dart:31`) | `<appDocs>/smag_images/<remoteId>.jpg` | Von Nextcloud heruntergeladene Bilder |

**Konkrete Befunde:**

1. **Unbemerkte Duplizierung & erneuter Upload:**
   - `SyncService` setzt `localImagePath` auf `smag_images/<remoteId>.jpg` (`lib/services/sync_service.dart:76-78`, `113-116`, `137`, `332-334`).
   - `RecipeEditDraft.fromRecipe()` (`lib/ui/recipe_edit_draft.dart:42-44`) übernimmt `localImagePath` ins Textfeld `image`.
   - `RecipeProvider._prepareImage()` (`lib/state/recipe_provider.dart:130-134`) prüft `_imageStore.ownsPath(localImagePath)`. Da `smag_images/` nicht zu `smag_local_images/` gehört, kopiert SMAG beim Speichern eines gesyncten Rezepts das Cache-Bild nach `smag_local_images/` und überschreibt `recipe.image` mit dem lokalen Dateipfad.
   - **Auswirkung:** Für den `.smag`-Export darf man sich weder allein auf `localImagePath` noch allein auf `image` verlassen — die Bildauflösung muss beide Speicher abdecken (analog zu `RecipeViewScreen._buildImage()`, `lib/ui/recipe_view_screen.dart:202-258`).
2. **Stillschweigendes Umbenennen nicht unterstützter Formate (z. B. HEIC):**
   - `FileManagedRecipeImageStore._normalizedExtension()` (`lib/services/managed_recipe_image_store.dart:62-71`) lässt nur `.jpg`, `.jpeg`, `.png`, `.webp` durch und mappt alles andere (z. B. `.heic` von modernen Smartphone-Kameras) **ohne Re-Encoding** auf `.jpg`.
   - `FileManagedRecipeImageStore.persist()` (`lib/services/managed_recipe_image_store.dart:45`) ruft lediglich `source.copy(targetPath)` auf.
   - **Auswirkung:** Ein echtes JPEG-Re-Encoding beim Speichern löst neben der Dateigröße auch dieses Format-Risiko.
3. **Fehlende Bildbegrenzung in allen Eingangspfaden:**
   - `RecipeEditScreen._pickImageFromGallery()` (`lib/ui/recipe_edit_screen.dart:282`) ruft `_imagePicker.pickImage(source: ImageSource.gallery)` ohne `maxWidth`, `maxHeight` oder `imageQuality`.
   - `SyncService._downloadImage()` (`lib/services/sync_service.dart:290-300`) schreibt Server-Bytes unverändert nach `RecipeImageCache.save()`. Große Bilder, die über die Nextcloud-Web-UI hochgeladen wurden, bleiben also lokal und in `.smag` unskaliert.
4. **Aufräumen bei Löschung:**
   - `RecipeProvider.deleteRecipe()` (`lib/state/recipe_provider.dart:74-83`) löscht nur Dateien aus `smag_local_images/`, nicht aus `smag_images/`. (Vorbestehend, für die Planung des Bildlebenszyklus aber relevant.)

### 1.2 Datenmodell, JSON-Parsing & Verlust von Feldern

- `Recipe.toJson()` (`lib/domain/recipe.dart:75-94`) enthält `id` nur dann, wenn `remoteId != null`. `localId` und `localImagePath` sind bereits **nicht** Teil von `toJson()`.
- `Recipe.fromJson()` (`lib/domain/recipe.dart:54-73`) liest das vollständige Nextcloud-Cookbook-/schema.org-Format inklusive `totalTime`, `tool`, `keywords`, `dateCreated`, `dateModified`.
- **Wichtige Falle:** `RecipeParser._parseJsonRecipe()` (`lib/services/recipe_parser.dart:235-290`) **verwirft** `totalTime`, `dateCreated` und `dateModified`. Für `.smag` (`recipe.json`) muss daher **direkt `Recipe.fromJson()`** genutzt werden (nicht `RecipeParser.parsePlainText()`).
- **Wichtige Falle bei `RecipeProvider._prepareImage()` (`lib/state/recipe_provider.dart:116-128`):** Übergibt ein Import ein Rezept mit `image: "full.jpg"` und leerem `localImagePath`, bleibt `"full.jpg"` unverändert in `json_data` stehen, obwohl lokal keine Datei existiert. Beim `.smag`-Import muss `localImagePath` deshalb immer explizit auf die entpackte, gültige Bilddatei (oder leer) gesetzt werden.
- **Erhaltung nicht editierbarer Felder:** `RecipeEditDraft` (`lib/ui/recipe_edit_draft.dart:63-79`) hat keine Eingabefelder für `tool` und `totalTime`, bewahrt sie aber über `base.copyWith(...)`. Voraussetzung: `RecipeEditScreen(recipe: importedRecipe)` erhält das vollständig geparste `Recipe`-Objekt als `base`.
- **`displayCategory`-Fallback:** `Recipe.displayCategory` (`lib/domain/recipe.dart:147-148`) liefert hartkodiertes englisches `'Uncategorized'`. Beim Text-Teilen sollte eine leere Kategorie deshalb weggelassen statt als `'Uncategorized'` ausgegeben werden.
- **`RecipeDuration.toDisplay()` (`lib/services/recipe_duration.dart:8-26`):** Gibt sprachneutrale Kurzformen (`d`, `h`, `min`, `s`) zurück — gut geeignet für den Text-Export.

### 1.3 Nextcloud-Sync & Namenskollisionen

- Importierte `.smag`-Rezepte haben `remoteId == null` und werden von `RecipeProvider.saveRecipe()` (`lib/state/recipe_provider.dart:65-67`) automatisch als `SyncStatus.localOnly` gespeichert.
- Beim nächsten Sync lädt `SyncService.sync()` (`lib/services/sync_service.dart:159-190`) alle `localOnly`-Rezepte hoch; lokale Bilder in `smag_local_images/` werden dabei automatisch über WebDAV gestaged und hochgeladen (`lib/services/sync_service.dart:302-321`).
- **Kritischer Befund in der Push-Schleife:** `SyncService.sync()` (`lib/services/sync_service.dart:160-190`) fängt Fehler pro Rezept **nicht** ab. Hat ein importiertes `.smag`-Rezept denselben Namen wie ein bestehendes Nextcloud-Rezept, liefert die API HTTP 409 und bricht den **gesamten** Sync-Lauf ab.
  - **Konsequenz:** Eine lokale Duplikat-Warnung beim `.smag`-Import (case-insensitiver Namensvergleich) schützt Benutzer vor einem blockierten Sync.
- **Import-Ziel beim `.smag`-Import:** In `ImportScreen` (`lib/ui/import_screen.dart:353-390`) gibt es bereits den Dialog „Lokal importieren“ vs. „An Nextcloud senden“. Für `.smag` funktioniert beides — `SyncService.pushRecipe()` (`lib/services/sync_service.dart:251-270`) unterstützt lokale Bilder bereits über `_prepareRecipeForUpload()`.

### 1.4 Android Intent-Handling & Binder-Limit

Aktuell verarbeitet `android/app/src/main/kotlin/de/karoc/smagrecipe/MainActivity.kt` nur `ACTION_SEND` mit `text/plain` (URL-Extraktion) über `MethodChannel("de.karoc.smagrecipe/intent")` und `getInitialUrl`.

**Konkrete Befunde & Risiken:**

1. **Bug bei `onNewIntent` / Resume (`MainActivity.kt:30-48`):**
   - `onNewIntent()` setzt `pendingUrl` und `setIntent(intent)`.
   - `consumeIncomingUrl()` gibt `pendingUrl` zurück, ohne `setIntent(Intent())` aufzurufen (Zeilen 37–41).
   - Beim nächsten `AppLifecycleState.resumed` (`lib/ui/main_screen.dart:41-45`) liest `consumeIncomingUrl()` denselben `intent` erneut aus und öffnet den Import **doppelt**.
   - Beim Datei-Intent muss `setIntent(Intent())` in jedem Konsumpfad erfolgen.
2. **Kein Datei-Intent / kein `ContentResolver`:**
   - Telegram versendet `.smag`-Dateien beim Öffnen typischerweise per `ACTION_VIEW` (`intent.data` = `content://...`) oder beim Weiterleiten per `ACTION_SEND` (`EXTRA_STREAM` = `content://...`).
   - Der MIME-Type ist bei benutzerdefinierten Endungen oft `application/octet-stream`, `application/zip`, `application/x-zip-compressed` oder `*/*`.
   - **`pathPattern=".*\\.smag"` allein ist unzuverlässig**, weil `content://`-URIs von Messengern häufig keinen Dateinamen im URI-Pfad tragen (z. B. `content://org.telegram.messenger.provider/document/12345`).
3. **Android Binder Transaction Limit (~1 MB):**
   - Datei-Bytes dürfen **nicht** als `ByteArray` über den MethodChannel an Dart übergeben werden (sonst `TransactionTooLargeException` bei `.smag`-Dateien mit Bild).
   - Stattdessen muss Kotlin den `ContentResolver`-Stream mit Größenlimit in eine Datei unter `cacheDir` kopieren und nur den Dateipfad (plus optional den angezeigten Dateinamen) an Dart übergeben.
4. **Temporäre URI-Leserechte (`FLAG_GRANT_READ_URI_PERMISSION`):**
   - Der Stream muss direkt beim Verarbeiten des Intents in `cacheDir` kopiert werden, bevor der Intent gelöscht wird oder die Activity in den Hintergrund geht.
5. **Re-Entry-Schutz in `MainScreen` (`lib/ui/main_screen.dart:48-57`):**
   - Es fehlt ein Guard gegen parallele/wiederholte Intent-Navigation, falls `initState` und `didChangeAppLifecycleState(resumed)` kurz nacheinander laufen.
6. **API-33+-Kompatibilität:**
   - `EXTRA_STREAM` sollte über `IntentCompat.getParcelableExtra(intent, Intent.EXTRA_STREAM, Uri::class.java)` ausgelesen werden.

### 1.5 UI, Navigation, Lokalisierung & Tests

- **`RecipeViewScreen` (`lib/ui/recipe_view_screen.dart:84-103`):** Die `AppBar` enthält aktuell optional `1 / N` + `edit` + `delete_outline`. Ein einzelnes Share-Icon (`Icons.share_outlined`) mit BottomSheet (2 Aktionen: *„Als `.smag`-Datei teilen“* / *„Als Text teilen“*) — oder ein Überlaufmenü für Teilen/Bearbeiten/Löschen auf schmalen Screens — hält die Oberfläche ruhig. Exportiert wird immer `_current` (wichtig bei Swipe-Navigation).
- **`ImportScreen` (`lib/ui/import_screen.dart:18-51`):** Hat `DefaultTabController(length: 2)`. Ein dritter Tab *„Aus Datei“* (mit Button zum Öffnen einer `.smag`-Datei) fügt sich konsistent ein und berührt den bestehenden `smoke_flow_test.dart`-Einstieg (`+ -> Import`) nicht.
- **Lokalisierung (`lib/l10n/`):** `app_de.arb` und `app_en.arb` enthalten bisher keine Share- oder Datei-Import-Strings. Alle neuen Texte müssen in beide `.arb`-Dateien, anschließend `flutter gen-l10n` ausführen.
- **Build-Toolchain (`git log`):** Das Projekt ist auf Flutter `3.50`, SDK `^3.11.4`, JDK 21 und AGP 9 aktualisiert (`android/app/build.gradle.kts` nutzt `compileSdk = flutter.compileSdkVersion`, `minSdk = flutter.minSdkVersion`). Neue native Plugins müssen darauf geprüft werden.

---

## 2. Funktionale Anforderungen

### 2.1 Dateiformat `.smag` (Formatversion 1)

- **FR-FMT-01 (Container):** Eine `.smag`-Datei ist ein Standard-ZIP-Archiv (UTF-8-Dateinamen, unverschlüsselt) mit Dateiendung `.smag`.
- **FR-FMT-02 (Pflichtinhalt):** Das Archiv **muss** im Root-Verzeichnis genau eine Datei `recipe.json` enthalten.
- **FR-FMT-03 (Bildinhalt):** Das Archiv **darf** im Root-Verzeichnis genau eine Bilddatei enthalten (`full.jpg`, `full.png` oder `full.webp`; `.jpeg` wird beim Export auf `.jpg` normalisiert).
- **FR-FMT-04 (Formatversion & Metadaten in `recipe.json`):**
  - `recipe.json` entspricht dem Nextcloud-Cookbook-/schema.org-`Recipe`-JSON (`Recipe.toJson()`).
  - Ein optionales, nicht-kollidierendes Zusatzfeld `"smagFormatVersion": 1` kann zur späteren Weiterentwicklung enthalten sein (unbekannte höhere Versionen lösen eine verständliche Warnung aus; Nextcloud-kompatible Felder bleiben unangetastet).
  - **Keine** zusätzlichen Begleitdateien (`recipe.txt`, `recipe.md`) im Archiv.
- **FR-FMT-05 (Bereinigung beim Export):**
  - `id` (`remoteId`) **muss** entfernt werden.
  - Lokale Dateipfade (`/data/...`, `smag_local_images/...`, `smag_images/...`) **dürfen nicht** in `recipe.json` stehen.
  - Relative/Nextcloud-interne Bildreferenzen (`full.jpg`, `.../full.jpg`) werden nur gesetzt, wenn tatsächlich eine Bilddatei mit im Archiv liegt (`"image": "full.jpg"` bzw. passender Dateiname). Ist kein Bild vorhanden, ist `"image": ""`.
  - Hat das Rezept nur eine externe HTTP(S)-`image`-URL (nicht lokal vorhanden), bleibt diese URL unverändert in `recipe.json` erhalten (kein Download, kein Einbetten).
- **FR-FMT-06 (Dateiname):** Aus dem Rezeptnamen wird ein sicherer, lesbarer Dateiname erzeugt (Sonderzeichen/Pfadtrenner ersetzt, Whitespaces kollabiert, max. ~64 Zeichen, Fallback `recipe.smag`). Beispiel: `Spaghetti Bolognese` → `spaghetti-bolognese.smag`.

### 2.2 Export & Teilen als `.smag`

- **FR-SH-01 (Einstieg):** In `RecipeViewScreen` kann der Benutzer das aktuell angezeigte Rezept (`_current`) über die Share-Aktion als `.smag`-Datei teilen.
- **FR-SH-02 (Bildauflösung beim Export):** Das einzubettende Bild wird über einen zentralen Resolver in dieser Priorität ermittelt:
  1. `recipe.localImagePath`, sofern nicht leer und Datei existiert.
  2. `RecipeImageCache.imagePath(recipe.remoteId!)`, sofern `remoteId != null` und Datei existiert.
  3. `recipe.image`, sofern kein `http`/`https`-Prefix und lokale Datei existiert.
  4. Sonst kein eingebettetes Bild (falls `recipe.image` mit `http://`/`https://` beginnt, bleibt die URL in `recipe.json` erhalten).
- **FR-SH-03 (Temp-Datei & Share Sheet):** Die `.smag`-Datei wird im temporären App-Cache (`getTemporaryDirectory()`) erzeugt und über das Android Share Sheet (`ACTION_SEND`) mit MIME-Type `application/octet-stream` (oder `application/zip` — auf Android/Telegram auf Kompatibilität testen) geteilt.
- **FR-SH-04 (Fehlerbehandlung):** Schlägt das Erstellen/Teilen fehl, zeigt die App den bestehenden `showErrorDialog()` (`lib/ui/error_dialog.dart`).
- **FR-SH-05 (Keine Re-Komprimierung beim Export):** Der Export verpackt die gespeicherte Bilddatei direkt ohne erneute Skalierung (die Größenbegrenzung liegt in Abschnitt 2.5).

### 2.3 Import von `.smag`-Dateien

- **FR-IM-01 (Zugangswege):**
  1. **Android-Intent `ACTION_VIEW`:** Antippen einer `.smag`-Datei z. B. in Telegram oder einem Dateimanager.
  2. **Android-Intent `ACTION_SEND`:** Teilen einer `.smag`-Datei an SMAG.
  3. **Manueller Fallback:** Neuer Tab *„Aus Datei“* (oder Button) im `ImportScreen`, um eine `.smag`-Datei per System-Dateiauswahl zu öffnen.
- **FR-IM-02 (Validierung):**
  - Verifizierung der Datei als gültiges ZIP (Magic Bytes `PK\x03\x04`) und Vorhandensein von `recipe.json` im Root.
  - JSON-Parsing über `Recipe.fromJson()` nach expliziter Prüfung, dass das Root-Element ein JSON-Objekt (`Map<String, dynamic>`) ist.
  - Mindestens ein gültiger Rezeptname (sonst Fallback `importedRecipe` oder Fehlermeldung).
  - Unbekanntes/unsicheres `image`-Feld ohne eingebettete Bilddatei: Nur `http://` oder `https://` übernehmen; alle lokalen/relativen Pfade werden auf `""` geleert.
- **FR-IM-03 (Isolierung vom Absender):**
  - Beim Import werden `localId = null`, `remoteId = null` und `syncStatus = SyncStatus.localOnly` erzwungen.
  - Ein eingebettetes Bild wird zuerst in einen eindeutigen Temp-Pfad entpackt und **erst beim Speichern** durch `ManagedRecipeImageStore.persist()` dauerhaft nach `smag_local_images/` übernommen (bzw. bei Abbruch im Editor wieder verworfen/aufgeräumt).
- **FR-IM-04 (Vorschau & Duplikat-Prüfung):**
  - Nach erfolgreichem Einlesen öffnet sich `RecipeEditScreen` mit dem vorausgefüllten Rezept (damit der Benutzer alle Felder prüfen, ggf. Kategorie/Titel anpassen und bestätigen kann — analog zum URL-/Text-Import).
  - Falls lokal bereits ein Rezept mit identischem Namen existiert (case-insensitiv, `trim()`), erscheint vor oder im Bestätigungsdialog ein deutlicher Hinweis (wegen HTTP 409 bei Nextcloud-Sync).
  - Optional: Ist ein Nextcloud-Konto verknüpft, kann derselbe Auswahldialog wie bei URL-/Text-Import (*„Lokal importieren“* / *„An Nextcloud senden“*) angeboten werden.
- **FR-IM-05 (Aufräumen):** Temporäre Import-Kopien aus `cacheDir` (inkl. entpacktem Bild) werden nach Abschluss oder Abbruch bereinigt (spätestens beim nächsten Import-Start).
- **FR-IM-06 (Intent-Konsumierung):** Jedes verarbeitete Datei-Intent wird **einmalig** konsumiert (`setIntent(Intent())` auch im `pending`-Pfad), damit beim Zurückkehren in die App kein erneuter Import ausgelöst wird.
- **FR-IM-07 (Fehlermeldungen):** Defekte, zu große oder ungültige Dateien (z. B. falsches Format, fehlendes `recipe.json`) zeigen eine lokalisierte, verständliche Fehlermeldung über `showErrorDialog()`.

### 2.4 Separates Teilen als Text

- **FR-TX-01 (Einstieg):** In `RecipeViewScreen` steht *„Als Text teilen“* als eigene Option neben *„Als `.smag`-Datei teilen“* zur Verfügung.
- **FR-TX-02 (Inhalt & Format):** Ein reiner, testbarer Formatter (`RecipeTextFormatter`) erzeugt gut lesbaren Klartext:
  - Titel (Zeile 1)
  - Metadatenzeile (nur gesetzte Felder): Kategorie (nicht `'Uncategorized'`), Portionen, Vorbereitungs-/Kochzeit via `RecipeDuration.toDisplay(..., spacedUnits: true)`
  - Optionale Beschreibung (wenn nicht leer)
  - Lokalisierte Überschrift **Zutaten / Ingredients** + Bullet-Liste (`• …`)
  - Lokalisierte Überschrift **Zubereitung / Instructions** + nummerierte Liste (`1. …`)
  - Optionale Quelle (`url`, wenn nicht leer)
- **FR-TX-03 (Übergabe):** Versand als `text/plain` über das Android Share Sheet (funktioniert direkt mit Telegram, Signal, WhatsApp, Zwischenablage, E-Mail).
- **FR-TX-04 (Kein Markdown-Rauschen):** Auf Telegram-kompatible, schlichte Formatierung achten; leere Abschnitte komplett weglassen.

### 2.5 Generelle Bildverkleinerung beim Speichern

- **FR-IMG-01 (Zielmaße & Metadaten-Entfernung):** Neu gespeicherte Rezeptbilder werden auf max. **1200 px** längste Seite und **JPEG-Qualität 82 %** normalisiert (kein Upscaling kleinerer Bilder). Die EXIF-Orientierung wird in die Pixeldaten übernommen; **alle Bild-Metadaten (EXIF, GPS, Kameradaten, XMP/IPTC) werden anschließend vollständig entfernt** (kein Speichern in SMAG und kein Mitgeben in `.smag`-Dateien).
- **FR-IMG-02 (Einheitliches Zielformat):** Nicht-JPEG-Eingänge (inkl. HEIC/HEIF, PNG, WEBP) werden sauber nach JPEG konvertiert (bei PNG mit Transparenz weißer oder neutraler Hintergrund). Das garantierte Re-Encoding stellt zugleich sicher, dass keine Kamera-/Standort-Metadaten im gespeicherten Bild verbleiben.
- **FR-IMG-03 (Abdeckung aller Eingangspfade):**
  1. Galerie-Auswahl in `RecipeEditScreen._pickImageFromGallery()` (`maxWidth: 1200`, `maxHeight: 1200`, `imageQuality: 82`). Hinweis: Da `image_picker` nicht garantiert alle EXIF-/XMP-Metadaten entfernt, läuft das Ergebnis anschließend trotzdem durch die Normalisierung mit Metadaten-Stripping (soweit nicht als bereits bereinigt markiert).
  2. Persistierung in `ManagedRecipeImageStore.persist()` (deckt Galerie-, `.smag`-Import- und manuell gesetzte lokale Bilder ab).
  3. Optional/später: `SyncService._downloadImage()` beim Herunterladen übergroßer oder metadatentragender Bilder aus Nextcloud (siehe Abschnitt 7).
- **FR-IMG-04 (Kein doppelter Qualitätsverlust):** Bereits von SMAG verwaltete Bilder (`ownsPath(sourcePath) == true`) werden nicht erneut komprimiert.
- **FR-IMG-05 (Kein UI-Freeze):** Re-Encoding außerhalb von `ImagePicker` läuft asynchron (Isolate/native API), damit die App auf schwachen Geräten flüssig bleibt.
- **FR-IMG-06 (Bestandsbilder):** Bereits gespeicherte Rezepte werden nicht ungefragt migriert (kein Datenverlustrisiko). Optional kann später eine Einmal-Bereinigung oder Re-Save beim Bearbeiten erfolgen.

---

## 3. Nicht-funktionale Anforderungen

- **NFR-SEC-01 (ZIP-Bombe / Ressourcenlimits):**
  - Maximale `.smag`-Dateigröße: **20 MB** (Prüfung bereits beim Kopieren aus dem `ContentResolver`-Stream in Kotlin!).
  - Maximale Anzahl Archiv-Einträge: **10**.
  - Maximale dekomprimierte Größe von `recipe.json`: **1 MB**.
  - Maximale dekomprimierte Größe der Bilddatei: **15 MB**.
  - Limit beim tatsächlichen Dekomprimieren erzwingen (nicht nur dem ZIP-Header-Feld vertrauen).
- **NFR-SEC-02 (Zip-Slip / Path Traversal):** Nur exakte Dateinamen im Archiv-Root akzeptieren (`recipe.json`, `full.jpg`, `full.png`, `full.webp`). Einträge mit `/`, `\`, `..` oder Unterverzeichnissen werden ignoriert bzw. abgelehnt.
- **NFR-SEC-03 (Pfad-Sanitization):** `image`-Werte in importierten `recipe.json`-Dateien werden niemals als lokaler Dateipfad akzeptiert.
- **NFR-PRIV-01 (Privacy by Design):** Keine Netzwerkzugriffe beim Öffnen/Exportieren einer `.smag`-Datei (externe Bild-URLs bleiben URLs und werden nicht automatisch nachgeladen).
- **NFR-PRIV-02 (Keine Bild-Metadaten):** In SMAG gespeicherte und per `.smag` exportierte Rezeptbilder dürfen keine EXIF-/GPS-/Kamera-Metadaten enthalten. (Orientierung wird vor dem Entfernen korrekt angewendet.)
- **NFR-PERF-01 (Binder-Limit):** Keine Übertragung ganzer `.smag`-Dateien als `ByteArray` über den `MethodChannel`; ausschließlich Dateipfade nach Streaming-Kopie in `cacheDir`.
- **NFR-PERF-02 (Speicherverbrauch):** Export-/Import-Dateien werden unter `getTemporaryDirectory()` angelegt und aufgeräumt.
- **NFR-L10N-01 (Lokalisierung):** Alle neuen UI-Texte und Fehlermeldungen in `lib/l10n/app_de.arb` und `lib/l10n/app_en.arb`; generierte Dateien via `flutter gen-l10n`.
- **NFR-COMPAT-01 (Nextcloud-Kompatibilität):** Importierte Rezepte bleiben vollständig kompatibel mit `RecipeDatabase`, `SyncService` und dem Nextcloud Cookbook REST-API-Schema.
- **NFR-DEP-01 (Toolchain):** Neue Pakete müssen mit Flutter `3.50`, Dart `^3.11.4`, JDK 21 und AGP 9 kompatibel sein.

---

## 4. Vorgeschlagene Architektur & betroffene Dateien

Entsprechend der Schichtung in [AGENTS.md](AGENTS.md) bleiben Widgets dünn; Logik liegt in `services/`:

| Schicht | Datei (neu / ändern) | Verantwortung |
|---|---|---|
| **Domain / Services (neu)** | `lib/services/recipe_image_resolver.dart` | Gemeinsame Bildauflösung für UI & Export (`localImagePath` → `RecipeImageCache` → `image`). |
| **Services (neu)** | `lib/services/smag_archive_service.dart` | Export (`.smag` ZIP erstellen, bereinigtes `recipe.json`, Temp-Datei, Dateinamen-Sanitization) & Import (Magic-Bytes, Größenlimits, Zip-Slip-Schutz, `Recipe.fromJson()`, Temp-Extraktion). |
| **Services (neu)** | `lib/services/recipe_text_formatter.dart` | Klartext-Formatierung eines `Recipe` für *„Als Text teilen“*. |
| **Services (neu/ändern)** | `lib/services/managed_recipe_image_store.dart` (+ ggf. `recipe_image_normalizer.dart`) | Verkleinern/Normalisieren neuer lokaler Bilder (JPEG, max. 1200 px, EXIF-Orientierung einbrennen, alle Metadaten entfernen). |
| **Services (neu)** | `lib/services/recipe_share_service.dart` | Dünner Wrapper um `share_plus` (testbar/mockbar). |
| **UI (ändern)** | `lib/ui/recipe_view_screen.dart` | Share-Aktion mit BottomSheet (*„Als `.smag`-Datei teilen“* / *„Als Text teilen“*) für `_current`; Nutzung von `RecipeImageResolver`. |
| **UI (ändern)** | `lib/ui/recipe_edit_screen.dart` | Galerie-Picker mit `maxWidth` / `maxHeight` / `imageQuality`. |
| **UI (ändern)** | `lib/ui/import_screen.dart` | 3. Tab *„Aus Datei“* (Fallback) + Annahme einer vorab übergebenen `initialSmagFilePath`-Datei + Duplikat-Namenswarnung. |
| **UI (ändern)** | `lib/ui/main_screen.dart` | Abruf von `getInitialPayload` (URL **oder** lokaler `.smag`-Cache-Pfad) + Re-Entry-Guard. |
| **Android (ändern)** | `android/app/src/main/kotlin/de/karoc/smagrecipe/MainActivity.kt` | Fix für `setIntent(Intent())` im Pending-Pfad; `ACTION_VIEW` & `ACTION_SEND` für Dateien; `ContentResolver`-Streaming mit 20-MB-Limit nach `cacheDir`; `PK\x03\x04`-Check; Rückgabe von Pfad an Dart. |
| **Android (ändern)** | `android/app/src/main/AndroidManifest.xml` | Intent-Filter für `ACTION_VIEW` / `ACTION_SEND` (`.smag`, `application/zip`, `application/octet-stream` — vor Release real mit Telegram testen!). |
| **L10n (ändern)** | `lib/l10n/app_de.arb`, `lib/l10n/app_en.arb` | Neue Keys für Teilen, Datei-Import, Duplikat-Hinweis, Fehlerfälle. |
| **Dependencies** | `pubspec.yaml` | `archive` (reines Dart), `share_plus`, `file_picker` (Fallback-Tab), ggf. `image` oder `flutter_image_compress` (Bild-Normalisierung). |

### Empfohlener Datenfluss: Teilen & Empfangen

```mermaid
flowchart LR
  A["RecipeViewScreen (_current)"] --> B["RecipeImageResolver"]
  B --> C["SmagArchiveService.exportToTempFile()"]
  C --> D["RecipeShareService (share_plus)"]
  D --> E["Telegram / Share Sheet"]
  E --> F["MainActivity.kt (ACTION_VIEW / ACTION_SEND)"]
  F -->|"Stream ≤ 20 MB → cacheDir"| G["MainScreen (MethodChannel: Dateipfad)"]
  G --> H["SmagArchiveService.importFromFile()"]
  H --> I["Duplikat-Check + RecipeEditScreen"]
  I -->|"Speichern"| J["RecipeProvider.saveRecipe() → localOnly"]
  J --> K["ManagedRecipeImageStore.persist() (normalisiert)"]
```

### Separater Nebenbefund (optionales Folge-Ticket)

- Der in Abschnitt 1.1 beschriebene Bug in `RecipeProvider._prepareImage()` (unverändertes Bearbeiten eines gesyncten Rezepts kopiert `smag_images/<remoteId>.jpg` nach `smag_local_images/` und löst erneuten Upload aus) sollte separat behoben werden, um unnötigen Sync-Traffic zu vermeiden.
- Ebenso wäre eine pro-Rezept-Fehlerisolierung in `SyncService.sync()` (Schritt 4) sinnvoll, damit ein einzelnes 409-Rezept nicht alle anderen Pending-Uploads blockiert.

---

## 5. Akzeptanzkriterien & Testplan

### 5.1 Automatisierte Tests (`flutter test`, ohne Gerät/Emulator lauffähig)

- **Unit: `test/services/smag_archive_service_test.dart`**
  - Round-Trip eines vollständigen Rezepts (inkl. `totalTime`, `tool`, `keywords`, Umlaute/Emojis, Bild) → verlustfrei bis auf `remoteId`/`localId`.
  - Export entfernt `id` und lokale Dateipfade; setzt `image: "full.jpg"` nur bei vorhandenem Bild.
  - Export behält externe `http`/`https`-Bild-URL, wenn kein lokales Bild existiert.
  - Export erzeugt sichere Dateinamen (Sonderzeichen, Slashes, leerer Name).
  - Import lehnt Nicht-ZIP, fehlendes `recipe.json`, kaputtes JSON, JSON-Array statt Objekt, Path-Traversal (`../evil.jpg`), > 10 Einträge und überschrittene Größenlimits sauber ab.
  - Import verwirft lokale Dateipfade in `recipe.json` (kein Übernehmen von `/data/...`).
  - Import erzwingt `localId == null`, `remoteId == null`.
- **Unit: `test/services/recipe_text_formatter_test.dart`**
  - Vollständiges Rezept (DE & EN Überschriften).
  - Rezept mit leeren Feldern (keine leeren Überschriften, kein `'Uncategorized'`).
- **Unit: `test/services/recipe_image_resolver_test.dart`**
  - Prioritätsreihenfolge: `localImagePath` → `RecipeImageCache` → lokales `image` → externe URL → leer.
- **Unit: `test/services/managed_recipe_image_store_test.dart`**
  - Großes Testbild wird auf max. 1200 px verkleinert und als gültiges JPEG gespeichert; EXIF-/GPS-Metadaten sind nach dem Speichern vollständig entfernt (Orientierung korrekt eingebrannt); kleines/bereits verwaltetes Bild wird nicht doppelt komprimiert.
- **Widget: `test/ui/import_screen_test.dart` / Erweiterung `recipe_view_screen`**
  - Duplikat-Namenswarnung bei gleichem Titel (case-insensitiv).
  - Share-Aktion öffnet Auswahl mit `.smag` und Text.

### 5.2 Manuelle Tests auf echtem Android-Gerät (mit Telegram)

- Rezept mit Galerie-Foto (auch > 4000 px / HEIC / mit GPS-EXIF) erstellen → gespeicherte Datei prüfen (≤ 1200 px, JPEG, korrekte Orientierung, keine EXIF-/GPS-Metadaten).
- Gesynctes Nextcloud-Rezept (Bild nur in `smag_images/`) als `.smag` exportieren und per Telegram versenden.
- Empfangene `.smag`-Datei in Telegram:
  1. Direkt antippen (`ACTION_VIEW`) → SMAG öffnet `RecipeEditScreen` mit allen Feldern und Bild.
  2. Weiterleiten → „Mit SMAG teilen“ (`ACTION_SEND`) → funktioniert ebenfalls.
  3. Im `ImportScreen` über den Datei-Tab auswählen → funktioniert ebenfalls.
- App aus dem Hintergrund holen (Resume) → derselbe Import öffnet sich **nicht** erneut.
- Importiertes Rezept speichern, anschließend Nextcloud-Sync ausführen → Rezept inkl. Bild erscheint sauber in Nextcloud Cookbook.
- Rezept mit bereits vorhandenem Namen importieren → Duplikat-Warnung erscheint.
- *„Als Text teilen“* an Telegram senden → sauber formatierter, gut lesbarer Text.
- Eine beliebige `.zip`-Datei oder kaputte `.smag`-Datei öffnen → verständliche Fehlermeldung, kein Crash.

---

## 6. Empfohlene Umsetzungsreihenfolge

1. **Phase 1 — Bildverkleinerung beim Speichern** (`ImagePicker`-Limits + `ManagedRecipeImageStore`-Normalisierung + Tests). Kleinster Schnitt, sofortiger Nutzen auch ohne `.smag`.
2. **Phase 2 — Reine Dart-Services** (`RecipeImageResolver`, `RecipeTextFormatter`, `SmagArchiveService` + Unit-Tests). Komplett ohne native Android-Änderungen testbar.
3. **Phase 3 — Teilen in der UI** (`share_plus`, Share-BottomSheet in `RecipeViewScreen`, L10n DE/EN).
4. **Phase 4 — `.smag`-Import (Fallback + Android-Intents)** (`ImportScreen` Datei-Tab mit `file_picker`, Duplikat-Warnung, `MainActivity.kt` + `AndroidManifest.xml`, Bugfix `setIntent(Intent())`, manuelle Telegram-Tests).

---

## 7. Festgelegte & noch offene Entscheidungen

**Festgelegt:**
- **Bildgröße:** Max. **1200 px** längste Seite (JPEG-Qualität 82 % als Standardvorschlag).
- **Bild-Metadaten:** Werden in SMAG **nicht** gespeichert (EXIF/GPS/Kamera/XMP nach Orientierungskorrektur vollständig entfernen).
- **Externe Bild-URLs im `.smag`-Export:** URLs bleiben unverändert URLs (kein automatischer Download/Einbetten).

**Noch offen (kurz vor Umsetzung klären):**
1. **`dateCreated` beim `.smag`-Import:** Originaldatum des Rezepts behalten oder beim Empfänger auf Importzeitpunkt setzen?
2. **Nextcloud-Download-Bilder (`SyncService._downloadImage()`):** Ebenfalls beim Download auf max. 1200 px begrenzen und Metadaten strippen, oder erst beim lokalen Speichern/Export?
3. **Android `ACTION_VIEW`-Filter:** Prüfen, ob `application/octet-stream` zu häufig in Androids „Öffnen mit…“-Dialog für fremde Dateien auftaucht; ggf. primär über Dateinamen-Filter + `ACTION_SEND` + In-App-Datei-Tab gehen.
