# Lexipedia — Projektübergabe / project handoff

Stand der Dokumentation: 2026-11-28. **Quellcode auf GitHub `main` ist die maßgebliche Wahrheit**; vor Änderungen immer den neuesten Commit, offene Issues und GitHub Actions prüfen.

- **Website (direkt):** https://sowestart.github.io/lexipedia/
- **Repository:** https://github.com/SoWeStart/lexipedia
- **Tests/CI:** https://github.com/SoWeStart/lexipedia/actions
- **Offener Semantik-Benchmark:** https://github.com/SoWeStart/lexipedia/issues/1

> Die Website-Adresse ist die vorgesehene GitHub-Pages-Adresse. Diese Dokumentation ist **keine Aussage**, dass der neueste Deploy oder die externe Modell-CDN jederzeit erreichbar ist. Online separat prüfen.

## 1. Ziel und nicht verhandelbare Produktanforderungen

Kostenloses, öffentlich erreichbares Wikipedia-Worterratenspiel nach dem **Spielprinzip** von Pedantle, aber mit eigenem Code, eigener Gestaltung und **beliebig vielen Runden statt eines Rätsels pro Tag**. Funktioniert mobil (Android/iPhone) und am Desktop als installierbare PWA. Ein Freund soll die Website ohne Login öffnen können; ein geteilter Rätsellink soll denselben Artikel öffnen. Es soll weder bezahlte KI-API noch ein ständig laufender privater PC nötig sein. Keine laufenden Hostingkosten im vorgesehenen Rahmen von GitHub Pages.

Prioritäten des Nutzers:
1. **Gute, nachvollziehbare semantische Hinweise** sind wichtiger als Features oder Animationen. Das Wort `animal` darf NICHT unter `a`, `is`, `the` etc. erscheinen.
2. **Keine generische KI-/ChatGPT-/SaaS-Dashboard-GUI.** Beibehalten: eigene, typografisch redaktionelle/archivarische Ästhetik. Keine vorgegebenen **„Starte mit …“**-Wortchips.
3. **Nicht wahllos jede Wikipedia-Seite.** Rätsel sollen bekannt/relevant, abwechslungsreich, semantisch erschließbar und überwiegend mittelschwer sein, wie bei Pedantle. Die vom Nutzer gelieferte Liste älterer Rätsel reicht von `Confirmation bias`, `Coulomb's law`, `Pelican`, `Electric field`, `Perfume` über `Nuclear fusion`, `Square root`, `Michael Jordan` bis `Trilobite`. Kein Fokus allein auf Berühmtheiten und keine völlig obskuren Zufallstitel.
4. **Immer den direkten Website-Link** https://sowestart.github.io/lexipedia/ in Updates an den Nutzer schreiben.
5. Möglichst selbstständig arbeiten, konkrete Tests machen und Ergebnisse **ehrlich mit Einschränkungen** melden; keine ungetestete „perfekte Semantik“ versprechen.

## 2. Original-Spielmechanik als verbindliche Referenz

- Ein Wikipedia-Titel und die Worte einer Einleitung werden verborgen; Wortbalken entsprechen der Wortlänge, Interpunktion und Absatzstruktur bleiben sichtbar.
- **Antippen eines verdeckten Wortbalkens** zeigt die Buchstabenzahl kurzzeitig, ohne einen Rateversuch auszulösen.
- Eingabe **eines Wortes je Versuch**, Groß-/Kleinschreibung unwichtig.
- **Exakte Treffer** decken alle passenden Vorkommen grün auf; Wortstämme/Flexionsformen können zusammenpassen (englische Beispiele: `fly`/`flies`, `mosquito`/`mosquitoes`, `be`/`is`/`are`). Nicht verwandte Wörter dürfen durch zu aggressives Stemming nicht irrtümlich exakt gelten.
- **Semantische Hinweise** werden für *jedes verdeckte Einleitungswort* separat berechnet, NICHT bloß für den Artikeltitel. Für eine verwandte Zielposition kann das **geratene Wort** in einer abgestuften, gedämpften Farbe erscheinen, obwohl dort ein anderes Wort steht. Ein stärkerer Hinweis kann einen alten verdrängen. Exakte Treffer haben Vorrang. Zielwort/Titelwörter werden **niemals grau/semantisch** angezeigt; nur exakt aufgedeckt.
- Beispiel der gewünschten Suchrichtung bei Lösung `mosquito`: `biology` → `animal` → `insect` → `fly` → `mosquito` (keine Garantie monotoner numerischer Distanz, aber intuitive Richtung). Es ist kein allgemeines Synonymspiel.
- Gewinn, wenn **alle Titelwörter** exakt erraten wurden. Danach Ergebnis, optional vollständige Wikipedia-Einleitung zeigen; weitere Runden jederzeit.
- Semantische Hinweise für **Funktionswörter** (`a`, `is`, `the`, `of` etc.) ausdrücklich verbieten, aber diese bei exakter Eingabe normal aufdecken.
- Zahlen und Jahreszahlen benötigen eigene, konsistente Regeln.

## 3. Verifizierbarer Softwarestand aus dem Repository

Stand beim letzten Lesen: `main`, Commit `d1234f4bae81a18223a736da54d151de8c14980d` („Try the next opening section when early prose is sparse“). **Spätere Commits können das ändern.**

- Statische HTML/CSS/JavaScript-Anwendung, kein Build nötig, GitHub Pages aus `main`/Repository-Root.
- Deutsch und Englisch, separate kuratierte Artikelpools. `src/pool.js` enthält `POOL`, `GERMAN_POOL`, Schwierigkeitsgewichtung (mittel bevorzugt), Themenwechsel, Dopplungsvermeidung; `src/wiki.js` überprüft Einleitungen und ruft die sprachspezifische Wikipedia-API ab. Eigene Auswahl und zufällige Reihenfolge statt beliebiger Wikipedia-Artikel.
- `src/core.js`: Wortnormalisierung, einfache Morphologie, Zustandsmodell, exakte/semantische Treffer, Funktionswortfilter, Titelgewinn, Hinweise.
- `src/semantic-worker.js`: asynchrone Semantik; englisches Modell `Xenova/all-MiniLM-L6-v2`, deutsches Modell `Xenova/paraphrase-multilingual-MiniLM-L12-v2` über Transformers.js im Browser (WASM, q8). Berechnet/kalibriert Ähnlichkeit, relative Ränge, Kontextspuren. **Modellqualität ist nicht systematisch im echten Endgerät validiert.** MiniLM-Satzembeddings können auch für Einzelwörter irreführend sein.
- `src/spelling.js`: optionale Rechtschreibprüfung; `src/language.js`: UI-Texte; `src/app.js`: UI, Runden, Speicherung, URL-Sharing; `styles.css`: visuelle Gestaltung; `sw.js`: PWA-Cache. Beim Ändern von JS/CSS Version-Query-Parameter, Service-Worker-Cache und Offline-Verhalten beachten.
- Lokale Rundenstände in `localStorage`; geteilte Links identifizieren dieselbe Seite, bieten **keinen synchronisierten Live-Multiplayer** und keinen fälschungssicheren Wettbewerb. Das URL-kodierte Titelwort ist nicht verschlüsselt.
- Kein serverseitiges LLM, keine kostenpflichtige Inferenz. Wikipedia und Modell-CDN sind Netzabhängigkeiten. PWA kann bei fehlendem Modell nur eingeschränkt semantische Hinweise geben.
- Tests: `npm test` (Node.js 22; `node --test tests/*.test.js`). GitHub Actions `.github/workflows/test.yml` führt diese Tests bei Push/PR aus. `tests/pool.test.js`, `tests/core.test.js`, `tests/semantics.test.js` enthalten Kernfälle. Browser-Smoketests sind ebenfalls vorhanden, müssen ggf. separat gestartet werden.
- Copyright: eigener MIT-Code; Wikipedia-Texte benötigen Quellen-/Lizenzhinweise; Modelle/Runtime-Lizenzen beachten; nicht behaupten, Pedantle-Code oder Wortmodell wäre übernommen worden.

## 4. Bekannte Einschränkungen / nächste Prüfungen

**Höchste Priorität: reales Wortmodell testen**, nicht nur gemockte Semantik-Tests:
- Testmatrix über 100+ Wortpaare und 10+ Themen: `math / biology / music / sport / religion / physics`, `animal / mammal / insect / fly / mosquito`, nahe und weit entfernte Begriffe, Polysemie und Wortformen.
- Für `animal` dürfen `a`, `is`, `the` niemals semantisch aufgedeckt werden; keine weit entfernten Themen als nahe durch bloße Satzembedding-Basisähnlichkeit.
- Echte Downloads via Hugging Face / jsDelivr auf Android und Desktop testen: Ladezeit, Größe, Speicherdruck, Laufzeit, Offline-Verhalten, CORS/CDN-Ausfälle.
- Bei unzureichender Qualität **Wortvektoren** (z.B. fastText) gegen MiniLM anhand realer Rankings, Lizenz, Downloadvolumen und Browserlaufzeit vergleichen; ein Hybrid aus Wortvektoren plus kuratierten Begriffsbeziehungen kann besser sein. Nicht ohne Benchmark behaupten, dass es besser ist.
- Sprachen getrennt bewerten; deutsches Stemming/Komposita sind keine triviale Übertragung englischer Morphologie.

**Artikelauswahl weiter validieren:** Kandidaten müssen in Wikipedia vorhanden sein, eine ausreichend informative Einleitung haben, thematisch gestreut sein und nicht sofort wiederholt werden. Geteilte Links müssen bei Neuaufruf denselben Artikel wählen. Mittlere Schwierigkeit bevorzugen, bekannte leichte und anspruchsvolle Artikel erlauben. Die vollständige Nutzerreferenz mit **100 historischen Pedantle-Titeln** ist in [docs/REFERENCE_PUZZLES.md](REFERENCE_PUZZLES.md) dauerhaft im Repository gespeichert. Sie dient als Schwierigkeits- und Themenreferenz, nicht als Liste obligatorischer Lösungen.

**UI/UX:** Mobile Schmalbildschirme, Landscape, Tastatur-/Focus-Verhalten, Screenreader, Zahl-auf-Balken per Tap, Win-Screen, Speicherrückkehr, geteilte Links auf zweitem Gerät, Dark/Light-Browser und Cache-Aktualisierung prüfen. Keine generischen Produkt-/KI-Dashboardkarten einführen.

**Deploy-/Teststatus:** GitHub-Repositories und Quelldateien sind über die GitHub-Verbindung abfragbar. GitHub-Action-Status und reale HTTPS-Seite **frisch prüfen**, statt aus einem älteren Bericht zu schließen, dass der aktuelle Stand online ist. Bei eingeschränktem Browser- oder CDN-Zugriff offen kennzeichnen, was nicht verifiziert werden konnte.

## 5. Arbeitsanweisung für einen neuen Chat / Coding-Agenten

1. **Zuerst** https://github.com/SoWeStart/lexipedia und diesen Übergabetext lesen, `main`-Commit, `README.md`, `AGENTS.md`, offene Issues und Actions prüfen. Nie annehmen, dass alte Chat-Anhänge oder Laufzeitdateien im neuen Chat vorliegen.
2. Konkrete Benutzeranforderung gegen obige Ziele prüfen; quelloffen, kostenfrei, ohne tägliches Limit bleiben. Keine fremden Repositories verändern.
3. Vor Änderungen `npm test`, danach zielgerichtete Regressionstests und UI-Test. Nur echte Messung als echten Live-Test ausweisen.
4. Änderungen direkt ins Projekt übernehmen oder, falls Zugriffsrechte fehlen, überprüfbaren PR/Dateipatch erstellen. Versions-/PWA-Cache-Einträge gegebenenfalls aktualisieren.
5. Abschließend Quelle/Commit, Testergebnisse, Grenzen und **immer direkte Website-URL** nennen. Dokumentation und Issues bei größeren Architekturänderungen mitpflegen.

## 6. Was das Archivieren dieses Chats bedeutet

Das **Archivieren des ChatGPT-Chats** beeinflusst GitHub-Repository, GitHub Pages, GitHub Actions und den Code nicht. Ein **neuer Chat** erhält jedoch nicht automatisch jeden Screenshot, Chattext oder ungespeicherten Zwischenstand. Dieser GitHub-Text dient deshalb als dauerhafte, für zukünftige Chats lesbare Projektbeschreibung. Einen neuen Chat am besten mit dem Repository-Link und `docs/HANDOFF.md` starten. Ein laufender Work-Auftrag ist ein **separater Chat**; das Archivieren hier führt ihn nicht aus, stoppt ihn aber auch nicht automatisch.
