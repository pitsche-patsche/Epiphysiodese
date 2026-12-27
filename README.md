# Hochwuchstherapie

Wachstumsdämpfung bei konstitutionellem Hochwuchs.
Kinderorthopädie im Emil-von-Behring-Krankenhaus.

Rechner für den Zeitpunkt der kompletten Epiphyseodese von distalem Femur und
proximaler Tibia, um eine definierte Endgröße zu erreichen. Multiplier-Methode
nach Paley. Läuft vollständig im Browser, offline, ohne Server und ohne
Datenübertragung.

Die Oberfläche besteht aus zwei umrandeten Blöcken:

Seit Fassung v15 stehen in beiden Blöcken, im Diagramm und in der Tabelle
zwei Rechnungen nebeneinander: links nach dem **Skelettalter**, rechts nach
dem **Lebensalter**.

**1 · Prognose ohne Eingriff** — aus Geschlecht, aktueller Körpergröße und
Alter wird die zu erwartende Endgröße berechnet. Das Lebensalter kann auch
aus dem Geburtsdatum bestimmt werden. Alter werden in Jahren und Monaten
eingegeben; Monatsangaben über 11 laufen korrekt über.

**2 · Epiphyseodese** — hier wird zwischen drei Fragen umgeschaltet:

- *sofort* — welche Reduktion und welche Endgröße ein Eingriff zum
  heutigen Zeitpunkt ergäbe, aufgeteilt nach distalem Femur und
  proximaler Tibia
- *zu einem Zeitpunkt* — dasselbe für ein frei gewähltes Operationsalter
  bzw. Operationsdatum
- *für eine Zielgröße* — der Zeitpunkt, zu dem das verbleibende knienahe
  Wachstum genau der erforderlichen Reduktion entspricht, mit Zeitfenster
  aus der Prognoseunsicherheit

Die Prognoseunsicherheit ist bei allen drei Fragen einstellbar: bei *sofort*
und *zu einem Zeitpunkt* ergibt sie eine Spanne der resultierenden Endgröße,
bei der *Zielgröße* das Zeitfenster. Ein Operationsdatum gibt es nur beim
Lebensalter, denn zu einem Skelettalter gehört kein festes Datum.

## Veröffentlichen

1. Neues Repository anlegen, z. B. `Epiphysiodese`. Sichtbarkeit: public
   (GitHub Pages ist bei privaten Repos kostenpflichtig).
2. Alle Dateien dieses Ordners in den Hauptzweig hochladen —
   `index.html` muss im Wurzelverzeichnis liegen.
3. **Settings → Pages → Source: Deploy from a branch**, Branch `main`,
   Ordner `/ (root)`, speichern.
4. Nach ein bis zwei Minuten ist die Seite unter
   `https://pitsche-patsche.github.io/Epiphysiodese/` erreichbar.

## Auf dem Home-Bildschirm ablegen

- **iPhone:** Seite in **Safari** öffnen (nicht Chrome), Teilen-Symbol →
  *Zum Home-Bildschirm*.
- **Android:** Seite in Chrome öffnen, Drei-Punkte-Menü → *App installieren*
  bzw. *Zum Startbildschirm hinzufügen*.

Danach startet der Rechner im Vollbild und funktioniert ohne Netz.

## Aktualisieren

Geänderte Dateien hochladen und dabei **beide** Versionsnummern
hochzählen: `const VERSION` in `sw.js` und `const APP_VERSION` in
`index.html` (am Ende des Skripts). Die erste erneuert den Cache, die
zweite erscheint im Fußbereich der Seite.

Die App sucht bei jedem Start nach einer neuen Fassung und lädt sich
einmal selbst neu, sobald sie eine findet — ein zweiter Start ist nicht
nötig. Klemmt es doch, hilft der Verweis *Aktualisierung erzwingen* im
Fußbereich: er verwirft Cache und Service Worker und lädt frisch. Von
außen wirkt derselbe Effekt, wenn man die Adresse mit einem Anhängsel
aufruft, etwa `…/Epiphysiodese/?neu`.

## Modell

Restwachstum je Segment = Länge × (M − 1). Die distale Femurfuge trägt rund
71 % des Femurwachstums, die proximale Tibiafuge rund 57 % des
Tibiawachstums. Segmentlängen werden aus der Körpergröße geschätzt
(Femur 27 %, Tibia 22 % der Stehhöhe). Der Zeitpunkt wird per Bisektion so
gesucht, dass die Summe beider Anteile der erforderlichen Reduktion
entspricht.

Im Diagramm markiert die gepunktete senkrechte Linie das aktuelle Alter, der
grüne Punkt den errechneten Zeitpunkt. In der Tabelle ist die Zeile des
aktuellen Alters eingerahmt; bereits verstrichene Zeilen sind blass gesetzt.

## Wichtig

Die Multiplikatortabellen stehen am Anfang des `<script>`-Blocks in `index.html` (seit Fassung v14):

- **Bein** (Femur und Tibia): nach Paley et al., *J Bone Joint Surg Am* 2000, monatsgenau, abgelesen aus der App
  „Paley Growth“ (Multiplier Charts).
- **Körpergröße**: nach *J Pediatr Orthop* 2004;24:732–7, monatsgenau, aus derselben App.

Bis v13 standen dort Näherungswerte, die deutlich abwichen. Damit berechnete Fälle sollten neu gerechnet werden.

Die altersbasierten Multiplikatoren sind vor dem Wachstumsschub am
zuverlässigsten und verlieren in der Entscheidungsphase an Präzision
(maximale SD des Vorhersagefehlers 7,0 cm bei Jungen mit 13,5 Jahren,
5,6 cm bei Mädchen mit 11,5 Jahren; für Extremitätenlängen 3,9 bzw. 3,2 cm).
Ab Beginn des Wachstumsschubs ist das Skelettalter dem chronologischen Alter
überlegen.

Rechenhilfe, kein Ersatz für Ganzbeinaufnahme, Skelettalterbestimmung und
klinische Beurteilung.

## Achsenkorrektur bei X- und O-Beinen (Entwurf)

Unter [`achsen/`](https://pitsche-patsche.github.io/Epiphysiodese/achsen/): temporäre Hemiepiphyseodese an
distalem Femur und/oder proximaler Tibia mit Platte oder Schraube. **Noch nicht klinisch geprüft, nur für
ärztliches Fachpersonal.** Rechenmodell nach Paley in der Darstellung von Wu et al., *J Orthop Surg Res*
2017;12:104 (CC BY 4.0); Bein-Multiplikatoren geglättet. Die Studienwerte zur Korrekturgeschwindigkeit stehen
mit Quellen auf der Seite; ausgewertet wurden nur die Zusammenfassungen.

Ein Planungsprotokoll hält die Vorhersage mit einem zufälligen Code fest (Ausdruck und Zeilen für eine Tabelle).
Ärztlich bestimmtes Skelettalter und Wert aus der Skelettalter-App werden getrennt festgehalten.
Die Seite speichert und überträgt dabei nichts.

## Auswertung eigener Fälle (Entwurf)

Unter [`auswertung/`](https://pitsche-patsche.github.io/Epiphysiodese/auswertung/): Tabelle behandelter Fälle aus
Excel einfügen, angezeigt werden Korrekturgeschwindigkeit, Vergleich zweier Messungen und Wachstum gegen Paley.
Die Auswertung läuft im Browser, die Seite kann keine Daten übertragen. Statistisch nicht geprüft.

## Kontakt

Kinderorthopädie im Emil-von-Behring-Krankenhaus
<peter.schmid@helios-gesundheit.de>
