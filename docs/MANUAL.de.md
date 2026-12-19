# SINDEN Zuschnittoptimierer — Benutzerhandbuch

**Sprache:** [English](./MANUAL.md) | [Español](./MANUAL.es.md) | [Português](./MANUAL.pt.md) | [Français](./MANUAL.fr.md) | **Deutsch** | [Italiano](./MANUAL.it.md)

_Vollständige Anleitung zu jedem Bildschirm, Button, Kontrollkästchen, Hinweis und jeder Einstellung_

## Inhalt

- [1. Arbeitsbereich & Schnellstart](#primeros-pasos) — Aufbau der 3-Spalten-Ansicht, verstellbare Trennlinien, Einheiten und Ihr erster Schnittplan.
- [2. Obere Leiste & Hauptmenü](#barra-superior) — Alle Schaltflächen der Kopfleiste und jede Funktion im Drei-Punkte-Menü (⋮).
- [3. Teile- und Plattentabellen](#tablas-entradas) — Maße schnell eingeben, Kontrollkästchen, Umsortieren, ausgeblendete Spalten (+N) und Menüs.
- [4. Bereich Schnittoptionen](#opciones-corte) — Schnittfuge (Sägeblattbreite) und alle 6 Projektschalter.
- [5. Hinweise, Zeilenfarben & Prüfung](#avisos-y-colores) — Bedeutung aller Farben, Warndreiecke, Symbole und Hinweise – vor und nach der Berechnung.
- [6. Schnittplan-Ansicht & Planschlösser](#visor-y-candados) — Zoomen, Schwenken, Alle anzeigen, Drehen, Farbpaletten und gute Schnittpläne per Schloss sperren.
- [7. Zusammenfassung & Geführte Schnittfolge](#resumen-y-cortes) — Ausnutzungskennzahlen, Reststück-Aufschlüsselung und geführte Guillotineschnitte Schritt für Schritt.
- [8. Einstellungsfenster](#configuracion) — Alle Optionen in den Tabs Allgemein, Optimierung und Leistung im Detail.
- [9. Import, Export & QR-Teileetiketten](#importar-exportar-etiquetas) — Import aus Excel/CSV, Werkstattberichte (PDF, PNG, SVG, Excel) und kalibrierte QR-Klebeetiketten.
- [10. Tastenkürzel, Datenschutz & Updates](#atajos-y-soporte) — Alle Tastenkürzel, 100 % Offline-Datenschutz, Diagnoseprotokolle und Suche nach Updates.

---

<a id="primeros-pasos"></a>
## 1. Arbeitsbereich & Schnellstart

_Aufbau der 3-Spalten-Ansicht, verstellbare Trennlinien, Einheiten und Ihr erster Schnittplan._

Der SINDEN Zuschnittoptimierer berechnet 2D-Guillotineschnittpläne für Plattenwerkstoffe (Holz, MDF, Melamin, Acryl, Glas, Metall) zu 100 % offline auf Ihrem Computer. Jedes Projekt wird intern exakt in Millimetern (mm) gespeichert, während Sie frei in Millimetern (mm), Zentimetern (cm) oder Zoll (in) arbeiten können.

> **Dreispaltiger Arbeitsbereich mit verstellbaren Trennlinien** — Links: Teile, Platten und Schnittoptionen. Mitte: Interaktiver Schnittplan. Rechts: Zusammenfassung und Schnittfolge.

| Bereich | Inhalt | Anpassung |
| --- | --- | --- |
| Linke Spalte (Eingaben) | Einklappbare Bereiche für Teile, Platten und Optionen. | Ziehen Sie die vertikale Trennlinie zwischen Links und Mitte. Doppelklick (oder Eingabetaste bei Fokus) setzt die Breite zurück. |
| Mittlere Spalte (Schnittplan) | Werkzeugleiste, maßstabsgetreue Schnittpläne, Maße, Bezeichnungen, Reststücke und hervorgehobener Schnitt. | Behält immer eine sichtbare Mindestbreite, damit der Schnittplan nie verschwindet. |
| Rechte Spalte (Ergebnisse) | Einklappbare Bereiche für Zusammenfassung (Tabs Gesamt / Einstellungen) und Schnittfolge. | Ziehen Sie die vertikale Trennlinie zwischen Mitte und Rechts. Die Spaltenbreiten werden automatisch gespeichert. |

- Schnellstart in 3 Schritten: (1) Lagerplattenmaße unter Platten eintragen, (2) benötigte Werkstücke unter Teile eintragen, (3) oben auf den grünen Button Berechnen klicken.
- Sofort ausprobieren? Klicken Sie im leeren Schnittplan-Bereich auf Beispielprojekt laden, um einen Testfall mit 40 Teilen zu öffnen.
- Neuinstallationen starten standardmäßig auf Englisch und in mm. Sowohl Ihre gewählte Sprache als auch Ihre Einheit (mm, cm oder in) bleiben beim nächsten Öffnen erhalten.

> [!TIP]
> **Arbeiten in Zoll (in):** Wenn in den Einstellungen Zoll (in) gewählt ist, können Sie Dezimalzahlen (24.5 oder 0.125) oder Brüche (24 1/2, 24-1/2, 3/8, 5/16") eingeben. Brüche werden beim Verlassen des Feldes automatisch umgerechnet, und die Flächen in der Zusammenfassung wechseln auf in² und ft².

---

<a id="barra-superior"></a>
## 2. Obere Leiste & Hauptmenü

_Alle Schaltflächen der Kopfleiste und jede Funktion im Drei-Punkte-Menü (⋮)._

> **Aufbau der oberen Werkzeugleiste** — Links: Projektname und Hauptaktionen. Rechts: Zurück/Wiederh., Sprache, Design, Einstellungen, Handbuch (?) und Hauptmenü (⋮).

### Schaltflächen der oberen Leiste

| Schaltfläche / Steuerung | Beschreibung |
| --- | --- |
| **Berechnen (grün)** | Startet die Optimierung komplett neu mit allen aktiven Teilen, aktiven Platten, Optionen und Einstellungen. Sind Schnittpläne per Schloss gesperrt, wird vor dem Aufheben der Sperren nachgefragt. |
| **Neu berechnen (N frei)** | Erscheint nur, wenn mindestens ein Schnittplan mit einem Schloss gesperrt ist. Behält gesperrte Pläne unverändert bei und optimiert nur die restlichen Teile auf den freien Plänen neu. |
| **Speichern / Speichern unter…** (`Strg+S / Strg+Umschalt+S`) | Speichert die offene .json-Projektdatei (Teile, Platten, Schnittoptionen, Optimierungseinstellungen und letztes Ergebnis). Ein Punkt neben dem Projektnamen zeigt ungespeicherte Änderungen an. Klicken Sie auf den Pfeil für Speichern unter… |
| **Zurück (Rückgängig)** (`Strg+Z`) | Macht die letzte Projektänderung rückgängig (bis zu 100 Schritte), einschließlich Zellbearbeitungen, Zeilenverschiebung, Importe, Tabellenleerung und Neues leeres Projekt. |
| **Wiederh. (Wiederholen)** (`Strg+Y / Strg+Umschalt+Z`) | Stellt eine rückgängig gemachte Änderung wieder her. |
| **Sprache (EN / ES / DE)** | Schaltet die gesamte Oberfläche, Schnittplan-Texte, Exporte und dieses Handbuch sofort zwischen den installierten Sprachen um. |
| **Design (Hell / Dunkel / Windows)** | Wechselt zwischen hellem Design, dunklem Design oder folgt automatisch dem Windows-Design. |
| **Einstellungen (Zahnrad)** | Öffnet das Einstellungsfenster (Einheiten, Maßreihenfolge, Dezimalstellen, Optimierungsregeln, Teileanordnung, Beschnitt und CPU-Kerne). |
| **Benutzerhandbuch (?)** (`F1`) | Öffnet jederzeit dieses integrierte Offline-Handbuch. |
| **Hauptmenü (⋮)** | Öffnet Datei-, Import-/Export-, Etiketten-, Diagnose-, Update- und Unterstützungsoptionen. |

| Option im Hauptmenü (⋮) | Funktion |
| --- | --- |
| Neues leeres Projekt | Leert das aktuelle Projekt für einen Neustart. Fragt bei ungespeicherten Änderungen nach und lässt sich trotzdem mit Strg+Z rückgängig machen. |
| Projekt laden (Strg+O) | Öffnet eine gespeicherte SINDEN-.json-Projektdatei samt Teilen, Platten, Optionen, Einstellungen und letztem Schnittplan (setzt den Rückgängig-Verlauf zurück). |
| Importieren… | Öffnet den Import für Excel (.xlsx), CSV/TSV oder direktes Einfügen aus Excel in Teile oder Platten. |
| Exportieren… | Öffnet das Exportfenster für PDF-Berichte, PNG-Bilder, SVG-Vektorgrafiken oder Excel-Arbeitsmappen (.xlsx). |
| Teileetiketten drucken | Öffnet den QR-Klebeetiketten-Generator (PDF-Bögen + 100-%-Testseite zur Druckerkalibrierung). |
| Benutzerhandbuch (F1) | Öffnet dieses integrierte Handbuch. |
| Problem melden | Exportiert eine lokale Diagnose-Textdatei (letzte Aktionen und technische Fehler) zur Fehleranalyse. Es wird nichts automatisch ins Internet gesendet. |
| Über | Zeigt Programmversion, Lizenzinfos und den Button Nach Updates suchen (verbindet sich nur auf Ihren Klick mit GitHub). |
| ♥ Projekt unterstützen | Öffnet ein kurzes Hinweisfenster mit freiwilligem PayPal-Spendenlink (öffnet im Webbrowser). Alle 100 Programmstarts erscheint eine freundliche Erinnerung ohne Ihre Arbeit zu blockieren. |

---

<a id="tablas-entradas"></a>
## 3. Teile- und Plattentabellen

_Maße schnell eingeben, Kontrollkästchen, Umsortieren, ausgeblendete Spalten (+N) und Menüs._

Sowohl Teile als auch Platten funktionieren wie schnelle Eingabetabellen. Mit der Eingabetaste springen Sie direkt zur nächsten Zelle; in der letzten Zeile wird automatisch eine neue Zeile angelegt. Die Zahl in der Kopfzeile jedes Bereichs zeigt die Summe aller aktiven Stückzahlen (markierte, gültige Zeilen).

| Spalte / Element | Wo | Funktion |
| --- | --- | --- |
| Kopfzeilen-Häkchen | Teile & Platten | Aktiviert oder deaktiviert alle Zeilen der Tabelle auf einmal. |
| Zeilen-Häkchen | Teile & Platten | Bezieht die Zeile ein (angehakt) oder schließt sie vorübergehend aus (abgewählt), ohne sie zu löschen. Deaktivierte Zeilen erhalten keine Ergebnisfarben. |
| Länge / Breite | Teile & Platten | Maße in der aktiven Einheit (mm, cm oder in). Reihenfolge kann in den Einstellungen auf Breite × Länge umgestellt werden. Akzeptiert Punkt oder Komma sowie Brüche bei Zoll. |
| Anz. (Anzahl) | Teile & Platten | Ganze Zahl (mindestens 1). Beim Überfahren oder Fokus erscheinen Auf-/Ab-Pfeile; auch die Pfeiltasten ↑/↓ funktionieren. Das Mausrad ist gesperrt, damit beim Scrollen keine Werte versehentlich geändert werden. |
| Prio. (Priorität) | Nur Teile (wenn aktiv) | Ganze Zahl von 1 bis 99, wobei 1 die HÖCHSTE Priorität ist (wird zuerst auf den ersten Platten platziert). Nutzt ebenfalls Auf-/Ab-Pfeile. |
| Bezeichnung | Nur Teile (wenn aktiv) | Freier Name (z. B. Seite links, Tür A), sichtbar im Schnittplan, in der Schnittfolge, in Exporten und auf QR-Etiketten. |
| Material | Teile & Platten (wenn aktiv) | Materialname mit Autovervollständigung bereits verwendeter Werte. Teile werden NUR auf Platten mit exakt demselben Material platziert. |
| Kanten | Nur Teile (wenn aktiv) | 4-Seiten-Auswahl für Kantenband (Oben, Rechts, Unten, Links). Wird als kräftige Markierung im Schnittplan, im PDF und auf QR-Etiketten gezeichnet. |
| Maserung | Nur Teile (wenn aktiv) | Legt fest, ob ein Teil um 90° gedreht werden darf: Frei (frei drehbar), Längs (Maserung längs) oder Quer (Maserung quer). |

### Tabellen- und Zeilenaktionen

| Schaltfläche / Steuerung | Beschreibung |
| --- | --- |
| **Zeile hinzu (+)** | Fügt am Ende von Teile oder Platten eine neue leere Zeile ein. |
| **Schnellimport** | Öffnet das Importfenster direkt mit dieser Tabelle (Teile oder Platten) als Ziel. |
| **Tabelle leeren (Papierkorb)** | Entfernt alle Zeilen nach einer Sicherheitsabfrage mit Zeilenanzahl. Weiterhin mit Strg+Z rückgängig machbar. |
| **Ziehgriff** | Vertikal ziehen, um Zeilen neu zu ordnen. Auch über Nach oben / Nach unten im Zeilenmenü verfügbar. |
| **Zeile duplizieren** | Erstellt direkt darunter eine exakte Kopie der Zeile (im Zeilenmenü ⋮). |
| **Länge ↔ Breite tauschen** | Tauscht Länge und Breite dieser Zeile mit einem Klick (im Zeilenmenü ⋮). |

> [!NOTE]
> **Ausgeblendete Spalten (+N-Anzeige) bei schmaler Eingabespalte:** Jede Zeile bleibt stets übersichtlich einzeilig. Wird die linke Spalte bei aktiven Zusatzoptionen schmaler gezogen, blenden sich Spalten in dieser Reihenfolge aus: Maserung → Kanten → Bezeichnung → Material → Priorität (Häkchen, Länge, Breite und Anz. bleiben immer sichtbar). In der Kopfzeile erscheint +N und in jeder Zeile ein kleiner Punkt (hervorgehoben, wenn ein ausgeblendetes Feld einen Wert hat). Klicken Sie auf den Punkt oder das Zeilenmenü ⋮, um ausgeblendete Felder zu bearbeiten, ohne den Bereich zu verbreitern.

---

<a id="opciones-corte"></a>
## 4. Bereich Schnittoptionen

_Schnittfuge (Sägeblattbreite) und alle 6 Projektschalter._

Der Bereich Optionen unten in der linken Spalte steuert Schnittregeln, die direkt in der jeweiligen Projektdatei gespeichert werden.

> **Kanten (4 Seiten) und Maserungsrichtung** — Kanten markieren die mit Kantenband zu belegenden Seiten; Maserung fixiert die Teileausrichtung zur Plattenmaserung.

| Option | Standard | Wirkung |
| --- | --- | --- |
| Schnittfuge (Kerf) | 0 mm | Sägeblattbreite, die pro Schnitt abgetragen wird (z. B. 3 mm oder 1/8 in). Wird in mm gespeichert und in die aktive Einheit umgerechnet. |
| Auf eine Platte begrenzen | Aus | Begrenzt die Optimierung auf höchstens 1 Platte insgesamt. Teile, die nicht mehr darauf passen, werden als nicht platziert gemeldet. |
| Teilebezeichnungen | Aus | Blendet die Spalte Bezeichnung unter Teile ein, damit Namen im Schnittplan, in Exporten und auf QR-Etiketten erscheinen. |
| Materialien | Aus | Blendet die Spalte Material in Teile und Platten ein. Jedes Material wird getrennt optimiert und neben jedem Plattentitel angezeigt. |
| Kanten | Aus | Blendet die 4-Seiten-Kantenauswahl unter Teile ein, sodass bekantete Seiten im Schnittplan, PDF und auf Etiketten markiert werden. |
| Maserungsrichtung | Aus | Blendet die Spalte Maserung unter Teile ein (Frei / Längs / Quer). Teile mit fester Maserung werden nicht gegen die Plattenmaserung gedreht. |
| Teilepriorität | Aus | Blendet die Spalte Prio. ein (1 = höchste, 99 = niedrigste). Ist sie aus, haben alle Teile gleiche Priorität und die schnellste Haupt-Engine (PackingSolver) läuft. Bei unterschiedlichen Prioritäten werden Teile mit Priorität 1 zuerst platziert und verbleibende Lücken aufgefüllt. |

> [!WARNING]
> **Prioritätsregel (1 = zuerst):** Kleinere Zahlen bedeuten HÖHERE Priorität: Teile mit Priorität 1 kommen zuerst auf die ersten Platten, danach 2, 3 usw. Lassen Sie Teilepriorität ausgeschaltet, wenn keine feste Reihenfolge nötig ist – bei gleicher Priorität erzielt die Haupt-Engine die beste Plattenausnutzung.

---

<a id="avisos-y-colores"></a>
## 5. Hinweise, Zeilenfarben & Prüfung

_Bedeutung aller Farben, Warndreiecke, Symbole und Hinweise – vor und nach der Berechnung._

> **Visuelle Zustände der Zeilen in der Teiletabelle** — Vorab-Warnung (gestrichelter Rahmen) im Vergleich zu Platzierungsergebnissen (grün, bernsteinfarben, rot oder ungefärbt bei deaktivierter Zeile).

### Symbole und Zeilenzustände im Überblick

| Schaltfläche / Steuerung | Beschreibung |
| --- | --- |
| **Warnung vor der Berechnung (gestrichelter Rahmen + gelbes Dreieck)** | Erscheint live VOR dem Klick auf Berechnen, wenn ein aktives Teil ein klares Problem hat: fehlendes Maß oder 0, keine aktive Platte dieses Materials oder Teil passt in keine Nutzfläche einer aktiven Platte (inkl. Drehung, Maserung und Beschnitt). Mit der Maus überfahren für den genauen Grund. Berechnen bleibt möglich. |
| **Grüne Zeile (alle platziert, z. B. 4/4)** | Alle angeforderten Stückzahlen dieses Teils wurden in der aktuellen Berechnung platziert. |
| **Bernsteinfarbene Zeile (teilweise platziert, z. B. 2/4)** | Einige Stückzahlen passten, andere blieben übrig. Den Grund sehen Sie direkt in der Zeile oder per Mouseover. |
| **Rote Zeile (keine platziert, z. B. 0/4)** | Kein einziges Stück dieses Teils konnte platziert werden. Prüfen Sie den Hinweis in der Zeile oder in der Zusammenfassung. |
| **Fortschrittsbalken & Abbrechen** | Erscheint während der Optimierung unter der oberen Leiste mit echtem Fortschritt (%) und aktiven CPU-Kernen. Abbrechen beendet den Lauf sauber, ohne Ihr letztes gültiges Ergebnis zu verlieren. |

| Grund für nicht platziertes Teil | Ursache | Lösung |
| --- | --- | --- |
| Größer als jede Platte | Das Teil überschreitet die Nutzfläche aller aktiven Platten (nach Abzug des Randbeschnitts und gemäß Maserung). | Größere Platte hinzufügen, Beschnitt in den Einstellungen verringern oder Drehung erlauben (Maserung = Frei). |
| Keine Platte für dieses Material | Materialien ist aktiv und keine aktive Platte trägt exakt denselben Materialnamen. | Aktive Platte mit diesem Material anlegen oder Schreibweise angleichen. |
| Passt nicht auf eine Platte | Auf eine Platte begrenzen ist eingeschaltet und der Platz auf der einen Platte reichte nicht aus. | Auf eine Platte begrenzen in den Optionen abschalten oder Stückzahlen reduzieren. |
| Keine Platten mehr verfügbar | Alle in der Plattentabelle eingetragenen Lagerplatten wurden aufgebraucht. | Stückzahl (Anz.) der Lagerplatten in der Plattentabelle erhöhen. |

> [!NOTE]
> **Warum Zeilenfarben beim Bearbeiten sofort verschwinden:** Sobald Sie ein Teil, eine Platte, eine Option oder eine Optimierungsregel ändern, verschwinden alle grünen/bernsteinfarbenen/roten Ergebnisfarben sofort und Schnittplan sowie Zusammenfassung zeigen an, dass sich Eingaben geändert haben. So verwechseln Sie nie ein altes Ergebnis mit neuen Maßen. Klicken Sie zum Aktualisieren auf Berechnen.

Tipp: Wenn oben in der Zusammenfassung der Hinweis „N Teile wurden nicht platziert“ erscheint, klicken Sie auf einen Eintrag in der Liste – der Bereich Teile öffnet sich automatisch, scrollt zur entsprechenden Zeile und hebt sie hervor.

---

<a id="visor-y-candados"></a>
## 6. Schnittplan-Ansicht & Planschlösser

_Zoomen, Schwenken, Alle anzeigen, Drehen, Farbpaletten und gute Schnittpläne per Schloss sperren._

### Werkzeugleiste des Schnittplans

| Schaltfläche / Steuerung | Beschreibung |
| --- | --- |
| **Ansicht sperren / entsperren** | Fixiert Zoom und Verschieben der Zeichenfläche, damit versehentliche Klicks oder Mausradbewegungen die Ansicht nicht verstellen. Sperrt NICHT den Schnittplan für Berechnungen (dafür dient das Schloss auf der jeweiligen Platte). |
| **Ansicht zurücksetzen** | Stellt den Standardzoom wieder her und zentriert den Schnittplan. |
| **Alle anzeigen** | Zeigt alle unterschiedlichen Schnittpläne gleichzeitig in einer Übersicht. Klicken Sie auf eine Karte oder nutzen Sie die Pfeile, um einen einzelnen Plan zu fokussieren. |
| **An Breite anpassen** | Skaliert den Schnittplan so, dass die Platten die verfügbare Fensterbreite sauber ausfüllen. |
| **Vergrößern (+) / Verkleinern (−)** | Ändert die Zoomstufe. Alternativ zoomen Sie mit Strg + Mausrad zur Cursorposition oder scrollen mit dem normalen Mausrad durch die Schnittpläne. |
| **Textgröße (+ / −)** | Vergrößert oder verkleinert die Schrift von Maßen und Bezeichnungen im Schnittplan. |
| **Farbpalette** | Wechselt zwischen integrierten Farbpaletten (optimiert für Hell- und Dunkelmodus). |
| **Maße ein- / ausblenden** | Schaltet Teilemaße und rote Außenbemaßungen im Schnittplan ein oder aus. |
| **Bezeichnungen ein- / ausblenden** | Blendet Teilebezeichnungen im Schnittplan ein oder aus (hilfreich bei vielen kleinen Teilen). |
| **Ansicht um 90° drehen** | Dreht die angezeigte Platte zwischen Quer- und Hochformat. Alle Maße, Bezeichnungen und Reststück-Texte bleiben stets aufrecht und gut lesbar. |
| **Schnellexport** | Direktzugriff auf das Exportfenster (PDF, PNG, SVG, Excel). |
| **Schnell-Etiketten** | Direktzugriff auf das Fenster für QR-Teileetiketten. |

> **Schnittpläne mit Schloss sperren und freie Pläne neu berechnen** — Gesperrte Schnittpläne bleiben fest; Neu berechnen optimiert nur die restlichen Teile auf freien Plänen neu.

### Planschlösser (gelungene Schnittpläne schützen)

| Schaltfläche / Steuerung | Beschreibung |
| --- | --- |
| **Freier Schnittplan** | Klicken Sie auf das geöffnete Schloss einer Plankarte, um genau diesen Schnittplan zu fixieren. |
| **Gesperrter Schnittplan** | Vor Änderungen geschützt. Beim Klick auf Neu berechnen (N frei) in der oberen Leiste bleiben gesperrte Pläne unverändert und nur die übrigen Teile werden neu optimiert. |

> [!NOTE]
> **Identische Schnittpläne (×N-Abzeichen) und Sparhinweis bei Sperren:** Bei aktivem Gleiche Platten stapeln werden identische Schnittpläne auf einer Karte mit ×N zusammengefasst (z. B. ×3 bedeutet, dieser Plan wird 3-mal zugeschnitten). Nach einem Neu berechnen mit Sperren vergleicht SINDEN im Hintergrund mit einer freien Volloptimierung: Ließen sich ohne Sperren Platten oder deutlich Verschnitt sparen, erscheint oben ein Hinweis, sodass Sie selbst entscheiden können, ob Sie die Sperren behalten oder komplett neu berechnen.

---

<a id="resumen-y-cortes"></a>
## 7. Zusammenfassung & Geführte Schnittfolge

_Ausnutzungskennzahlen, Reststück-Aufschlüsselung und geführte Guillotineschnitte Schritt für Schritt._

Die rechte Spalte enthält zwei einklappbare Bereiche: Zusammenfassung (mit den Tabs Gesamt und Einstellungen) und Schnittfolge.

| Kennzahl der Zusammenfassung | Bedeutung |
| --- | --- |
| Ausnutzungsbalken & -wert (%) | Anteil der gesamten Plattenfläche, der in nutzbare Teile gegenüber Reststücken/Verschnitt geht. |
| Verwendete Platten | Gesamtanzahl benötigter physischer Platten (inklusive wiederholter ×N-Pläne). |
| Teilefläche | Gesamtfläche aller platzierten Teile in mm², cm² oder in². Mit der Maus überfahren zeigt die Umrechnung in m² (bzw. ft² bei Zoll). |
| Restfläche / Verschnitt | Nicht durch Teile belegte Plattenfläche, darunter aufgeteilt in Nutzbare Reststücke (über dem Mindestrestmaß), Schmale Reste (Verschnitt) sowie Sägeblatt & Beschnitt. |
| Schnitte gesamt & Schnittlänge | Anzahl der Guillotineschnitte und gesamte laufende Wegstrecke des Sägeblatts. |
| Zugeschnittene Teile | Platzierte Teile im Verhältnis zu allen angeforderten Teilen (z. B. 40 / 40). |
| Erzeugte Reststücke | Anzahl der entstandenen rechteckigen Reststücke über alle Platten hinweg. |

> **Geführte Schritt-für-Schritt-Schnittfolge** — Das Auswählen einer Schnittzeile – oder ein Klick auf Start – hebt die gestrichelte Schnittlinie #N direkt im Schnittplan hervor.

- Jede Zeile der Schnittfolge zeigt: # (Schrittnummer), Teil (aktuell geschnittenes Maß), Schnitt (Achse und genaue Position ab Kante) sowie Ergebnis (Teilebezeichnung/-maß oder entstandenes Reststück).
- Klicken Sie auf eine beliebige Zeile, um genau diese Schnittlinie im mittleren Schnittplan mit der Markierung #N hervorzuheben.
- Klicken Sie auf Start für den geführten Modus: Eine kompakte Schrittkarte zeigt den aktiven Schnitt mit Zurück, Weiter und Stopp und wechselt am Ende der Platte automatisch zur nächsten.
- Der Tab Einstellungen in der Zusammenfassung zeigt eine schreibgeschützte Kurzübersicht über aktive Einheit, Schnittfuge, Anordnung und Regeln zur schnellen Kontrolle.

---

<a id="configuracion"></a>
## 8. Einstellungsfenster

_Alle Optionen in den Tabs Allgemein, Optimierung und Leistung im Detail._

| Tab | Einstellung | Optionen & Wirkung |
| --- | --- | --- |
| Allgemein | Anzeige- und Eingabeeinheit | Millimeter (mm), Zentimeter (cm) oder Zoll (in). Intern wird immer exakt in mm gespeichert. Die gewählte Einheit bleibt nach dem Neustart erhalten. Bei Zoll werden Dezimalzahlen und Brüche (24 1/2, 3/8) akzeptiert. |
| Allgemein | Maßreihenfolge | Länge × Breite oder Breite × Länge. Aktualisiert Tabellenspalten, Schnittplan-Beschriftungen und Exporte. |
| Allgemein | Sichtbare Dezimalstellen | 0, 1, 2 oder 3 Nachkommastellen für angezeigte Maße und Flächen (Eingabefelder bewahren bis zu 4 Dezimalstellen, damit nichts abgeschnitten wird). |
| Allgemein | Sprache | Wechselt sofort die Sprache der Oberfläche und des Handbuchs (Standard bei Neuinstallation: Englisch; erweiterbar für weitere Sprachen). |
| Allgemein | Erscheinungsbild (Design) | Hell, Dunkel oder Windows-Design folgen. |
| Optimierung | Gleiche Platten stapeln | Auto (fasst identische Schnittpläne unter ×N zusammen), Ja oder Nein (zeigt jede Platte einzeln). |
| Optimierung | Optimierungspriorität | Wenig Verschnitt (bevorzugt weniger Platten und größere zusammenhängende Reststücke) oder Weniger Schnitte (bevorzugt einfachere Schnittbäume mit weniger Sägedurchgängen). |
| Optimierung | Teileanordnung | Automatisch (lässt das größtmögliche Reststück, egal an welcher Seite), An Längskante bündeln (lässt einen langen Reststreifen an der gegenüberliegenden Längskante) oder An Kurzkante bündeln (lässt einen großen rechteckigen Restblock an der gegenüberliegenden Kurzkante). |
| Optimierung | Mindestmaß für Reststücke | Kürzeste Seitenlänge, die ein Reststück haben muss, um als nutzbares Reststück statt als schmaler Verschnitt zu zählen. |
| Optimierung | Randbeschnitt (Oben / Unten / Links / Rechts) | Rand, der vor dem Zuschnitt rund um die Rohplatte weggeschnitten wird (praktisch bei beschädigten Werkskanten). Wird automatisch von der Nutzfläche abgezogen. |
| Leistung | CPU-Kerne | Anzahl paralleler Threads für die Berechnung (Standard: Hälfte der verfügbaren Kerne). Mehr Kerne prüfen bei größeren Aufträgen mehrere Teilereihenfolgen gleichzeitig. |

> **Modi der Teileanordnung (physische Plattenkanten)** — Längskante und Kurzkante beziehen sich immer auf die physischen Plattenkanten – unabhängig davon, wie Sie die Ansicht drehen.

> [!TIP]
> **Die Teileanordnung verbraucht nie zusätzliche Platten:** In allen drei Modi (Automatisch, Längskante und Kurzkante) ermittelt SINDEN zuerst die Plattenanzahl und ordnet dann nur die Platte mit dem größten Rest jedes Materials (samt identischer ×N-Kopien) neu an; ein Moduswechsel ändert die Plattenanzahl nicht. Automatisch behält das größte Reststück; bei der Priorität „weniger Schnitte“ zählen zuerst die Schnitte.

Mit Standardwerte wiederherstellen unten links im Einstellungsfenster setzen Sie alle Optionen wieder auf die Werkseinstellungen zurück.

---

<a id="importar-exportar-etiquetas"></a>
## 9. Import, Export & QR-Teileetiketten

_Import aus Excel/CSV, Werkstattberichte (PDF, PNG, SVG, Excel) und kalibrierte QR-Klebeetiketten._

### Unterstützte Dateiformate

| Schaltfläche / Steuerung | Beschreibung |
| --- | --- |
| **Importieren (Excel .xlsx, CSV/TSV oder Einfügen)** | Wählen Sie das Ziel (Teile oder Platten) und die Quelleinheit (mm, cm oder in). Datei per Drag & Drop ablegen oder Zellen direkt aus Excel einfügen. Spalten werden automatisch erkannt und lassen sich in der Vorschau anpassen. |
| **PDF-Bericht exportieren** | Druckfertiges Vektor-PDF: eigene Kopfzeile, optionales Firmenlogo (PNG/JPG), optionale Zusammenfassung, 1 / 2 / 4 / 6 Platten pro Seite, Ausrichtung (Auto / Querformat / Hochformat), Zeichnung oben oder zentriert, Schriftgröße, Schnitttabellen, Datum und Seitenzahlen. |
| **PNG-Bild exportieren** | Scharfes Bild auf weißem Hintergrund vom aktiven Schnittplan oder allen Schnittplänen in Normaler (1600 px) oder Hoher Auflösung (2400 px). |
| **SVG-Vektorgrafik exportieren** | Skalierbare Vektorzeichnung des aktiven Schnittplans oder aller Pläne für CAD, Vektoreditoren oder verlustfreien Großdruck. |
| **Excel exportieren (.xlsx)** | Formatierte Arbeitsmappe mit bis zu 3 wählbaren Blättern: Allgemeine Zusammenfassung, Teile & Platten sowie Nummerierte Schnittfolge mit Reststücken. |
| **Teileetiketten drucken (QR-PDF)** | Erstellt pro zugeschnittenem Teil ein Etikett mit gestochen scharfem Vektor-QR-Code, Maßen, Plattennummer, Material, Kantenschema und optionalem Fertigungsauftrag. |
| **100-%-Druckerkalibrierungs-Testseite** | Bereits vor einer Berechnung verfügbar. Druckt das Etikettenraster mit Eck-Passmarken sowie exakten 100 mm × 50 mm Kontrolllinealen. |

> [!NOTE]
> **Import in eine befüllte Tabelle: Zusammenführen oder Ersetzen:** Enthält die Zieltabelle bereits Zeilen, fragt das Programm beim Import, ob Sie Zusammenführen (neue Zeilen anhängen), Ersetzen (vorhandene Zeilen leeren und nur importierte behalten) oder Abbrechen möchten. Erkannte Zusatzspalten (Bezeichnungen, Materialien, Kanten, Maserung, Priorität) aktivieren sich automatisch, und der gesamte Import lässt sich in einem Schritt mit Strg+Z rückgängig machen.

> **Etikettenbögen mit der 100-%-Testseite kalibrieren** — Im Maßstab 100 % (Tatsächliche Größe) drucken, Testseite gegen das Licht über den Etikettenbogen halten und den X/Y-Versatz in 0,5-mm-Schritten korrigieren.

- Enthält 7 gängige A4- und Letter-Avery-Vorlagen (3×7, 3×8, 2×7, 2×4, 3×10, 2×5, Letter 3×7) sowie ein vollständig benutzerdefiniertes Raster.
- Klicken Sie in der interaktiven Vorschau des ersten Bogens auf ein beliebiges Feld, um ab Etikett #N zu drucken – so nutzen Sie angebrochene Etikettenbögen ohne Verschwendung.
- Wählen Sie die Sortierung: Platte für Platte, Nach Teil, Nach Material oder Nach Größe.
- Ihre X/Y-Drucker-Versatzkorrektur (in mm, auch negative Werte) wird automatisch auf diesem PC gespeichert.

---

<a id="atajos-y-soporte"></a>
## 10. Tastenkürzel, Datenschutz & Updates

_Alle Tastenkürzel, 100 % Offline-Datenschutz, Diagnoseprotokolle und Suche nach Updates._

| Tastenkürzel | Aktion |
| --- | --- |
| F1 | Dieses Benutzerhandbuch öffnen oder schließen. |
| Strg + S | Aktuelles Projekt speichern (oder Speichern unter… bei neuem Projekt). |
| Strg + Umschalt + S | Projekt als neue .json-Datei speichern. |
| Strg + O | Bestehende .json-Projektdatei laden. |
| Strg + Z | Letzte Projektänderung rückgängig machen (bis zu 100 Schritte). |
| Strg + Y  oder  Strg + Umschalt + Z | Rückgängig gemachte Änderung wiederholen. |
| Strg + Mausrad | Schnittplan an der Cursorposition vergrößern oder verkleinern. |
| Mausrad (Schnittplan) | Bequem durch die Schnittpläne scrollen. |
| Eingabetaste (in Tabellen) | Zur nächsten Zelle wechseln; in der letzten Zeile neue Zeile anlegen. |
| Pfeiltasten ↑ / ↓ (Anz. / Prio.) | Ganzen Zahlenwert um 1 erhöhen oder verringern. |
| Esc | Geöffnetes Dialogfenster oder Dropdown-Menü schließen. |

> [!NOTE]
> **100 % Offline & Datenschutz:** Alle Schnittberechnungen, Importe, PDF-/Excel-Exporte und QR-Etiketten laufen vollständig lokal auf Ihrem PC. Nichts wird in eine Cloud hochgeladen. Die Anwendung verbindet sich NUR mit dem Internet, wenn Sie ausdrücklich auf Nach Updates suchen (unter Über) oder Mit PayPal spenden (öffnet Ihren Browser) klicken.

| Support-Werkzeug | Ort | Gut zu wissen |
| --- | --- | --- |
| Diagnoseprotokoll exportieren | Hauptmenü (⋮) → Problem melden | Speichert eine Klartextdatei auf Ihrem PC mit den letzten Aktionen und technischen Fehlern. Enthält keine Teilebezeichnungen oder Projektnamen, jedoch Maße letzter Berechnungen – vor dem Teilen prüfen. |
| Nach Updates suchen | Hauptmenü (⋮) → Über | Prüft auf der offiziellen öffentlichen GitHub-Releases-Seite, ob ein neuer signierter Windows-Installer vorliegt. Speichern Sie vor einer Aktualisierung immer Ihr Projekt. |
| Freiwillige Unterstützung | Hauptmenü (⋮) → ♥ Projekt unterstützen | Der SINDEN Zuschnittoptimierer ist kostenlos und bleibt kostenlos. Spenden erfolgen rein freiwillig über PayPal im Browser. |
