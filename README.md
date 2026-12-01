# Bettys Kochecke – Version 1.0.6

Persönlicher Rezeptgenerator mit Zutaten-Auswahl, Zufallsrezepten, Rezeptlinks und wiederverwendbaren Zutatenlisten-QR-Codes. Bereitstellung als statische Webseite, z. B. über Cloudflare Pages.

## Aktueller Stand

- **227 Rezepte**, darunter die gemeinsam ausgearbeiteten Familienrezepte `betty001` bis `betty109`.
- **209 Zutaten** in den neun von der Anwendung unterstützten Kategorien.
- Die Anzeige der Rezeptanzahl wird beim Laden automatisch aus `data/recipes.json` berechnet.
- **Sauerrahm** hat die interne Zutaten-ID `schmand`, damit vorhandene Rezepte weiter funktionieren.
- Vier zuvor entfernte Internet-Rezepte (`q008`, `q017`, `q030`, `q067`) bleiben ausgeschlossen.
- Das doppelt vorhandene Carbonara-Rezept `v9_001` wurde entfernt. Die persönlich ausgearbeitete Fassung `betty003` bleibt enthalten.
- Vier Zutatenkategorien (`wurst`, `kalbfleisch`, `kuemmel`, `knoedelbrot`) wurden an die sichtbaren Kategorien angepasst.
- Die Webseite zeigt unten **Version 1.0.6** und die dynamische Rezeptanzahl.

## Deployment

Das ZIP enthält den gesamten aktuellen Projektstand. Die Dateien aus dem entpackten Ordner ins Repository übernehmen, Commit erstellen und Push durchführen. Danach die Seite neu laden (bei Bedarf Strg+F5).

Für die Webseite sind `index.html`, `app.js`, `styles.css`, `_headers`, `assets/` und `data/` erforderlich. Andere Textdateien sind Dokumentation.

## Toleranz für fehlende Zutaten (v1.0.3)

Das Dropdown erlaubt 0, 1 oder 2 fehlende Rezeptzutaten. Bei 0 ist der Filter wie bisher strikt. Fehlende Zutaten werden im Rezept gelb hervorgehoben. Die aktuelle Toleranz wird im lokalen Browser gespeichert und mit dem URL-Parameter `m=1` bzw. `m=2` sowohl in QR-Codes als auch in direkten Rezeptlinks übertragen. Fehlt `m` in alten Links, ist die Toleranz 0. Pasta-Austausch und Zitronensaft-aus-Zitrone werden weiterhin berücksichtigt. Die bisherige Mindestanforderung von zwei ausgewählten Zutaten bleibt erhalten.

## QR-Codes und gespeicherte Auswahlen

Neue QR-Codes verwenden wie zuvor `?z=v9.<bitmaske>&draw=1`; die Zutatenreihenfolge ist in 1.0.1 **unverändert**, sodass QR-Codes der unmittelbar vorherigen Projektfassung weiterhin funktionieren. Ältere Formatversionen werden nicht unterstützt; eine zusätzliche Rückwärtskompatibilität ist ausdrücklich nicht vorgesehen.

Der QR-Code speichert eine Zutaten-Auswahl, nicht ein festes Rezept. Jeder Scan zieht ein passendes Zufallsrezept. Ein direkter Rezeptlink verwendet einen Rezept-Identifier; für das entfernte Rezept `v9_001` existiert kein direkter Treffer mehr.

Lokale Zutaten-Auswahlen werden im Browser gespeichert. Salz, Pfeffer und Öl gelten als Grundzutaten. Gängige Pastasorten sind im Rezeptgenerator austauschbar; eine ausgewählte Zitrone kann Zitronensaft ersetzen.

## Datenhinweis

Rezepte sind redaktionelle Alltagsfassungen und nicht durchgängig probegekocht. Externe Quellen oder Bewertungen gelten gegebenenfalls für die verlinkten Inspirationsrezepte, nicht für die eigene Fassung.

## Neue Familienrezepte (v1.0.4)

46 neue Rezepte (`betty038` bis `betty083`) sind ergänzt. Die Rezepte wurden aus der gemeinsamen Einzelbesprechung übernommen; bereits vorhandene Gerichte wurden nicht dupliziert. Das bestehende Rezept `betty035` (Frittatenrollen) wurde mit 500 g Faschiertem und den zuletzt vereinbarten Gewürzen aktualisiert. Der Zutatenbestand wurde nur um tatsächlich benötigte Einträge erweitert.

Hinweis: Wegen der längeren Zutatenliste sind vorher erzeugte QR-Links möglicherweise nicht mehr kompatibel; eine Rückwärtskompatibilität war nicht gewünscht. Neue QR-Codes immer mit Version 1.0.4 erstellen.


## Änderung Version 1.0.6 (Zutatenvereinfachung)

- Weiterhin **227 Rezepte**, nun **209 Zutaten**.
- Entenkeulen mit Rotkraut werden statt Erdäpfelknödeln mit selbst gemachtem Erdäpfelpüree serviert.
- Pizza Bianca erhält einen selbst gemachten Pizzateig aus Mehl, Germ, Wasser, Öl und Salz (inklusive Gehzeit).
- Im Lachs-Blätterteig-Rezept wird allgemeines Pesto statt Pesto Rosso verwendet.
- In beiden Süß-Sauer-Rezepten ersetzt Essig den Reisessig.
- Die vier nicht mehr verwendeten Zutaten (Erdäpfelknödel, Pizzateig, Pesto Rosso, Reisessig) wurden entfernt.
- Durch die veränderte Zutatenliste müssen bisherige Zutatenlisten-QR-Codes ggf. neu erstellt werden.

## Version 1.0.6 – handschriftliche Familienliste

- Nach Abgleich der drei Fotos 26 bislang fehlende Gerichte ergänzt.
- Stand: 227 Rezepte, 209 Zutaten. Die bereits vorhandenen Rezepte bleiben unverändert.
- Unklare Stichworte wie „Lachs-Fix“, „Grillen“ und „Gebackenes Rindfleisch + …“ wurden nicht als eigene Rezepte interpretiert.
