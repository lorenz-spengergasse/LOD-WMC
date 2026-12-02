# Übungsquiz – Webentwicklung · 3AKIF

**10 Multiple-Choice-Fragen × 4 Punkte + 1 Freitextaufgabe × 15 Punkte = 55 Punkte**

Kreuze bei jeder Multiple-Choice-Frage **alle zutreffenden Aussagen** an. Für jede richtig angekreuzte oder richtig frei gelassene Option erhältst du einen Punkt.

### 1. Was landet im Git-Commit?

Du änderst in `style.css` die Textfarbe und führst `git add style.css` aus. Danach änderst du in derselben Datei auch die Schriftgröße und speicherst. Ohne ein weiteres `git add` führst du `git commit -m "Textfarbe anpassen"` aus.

- [ ] a) Der Commit enthält die Änderung der Textfarbe.
- [ ] b) Der Commit enthält auch die danach geänderte Schriftgröße.
- [ ] c) Die Änderung der Schriftgröße bleibt in deiner Arbeitsdatei erhalten.
- [ ] d) Der Commit wird durch `git commit` automatisch auf GitHub hochgeladen.

### 2. Welche HTML-Elemente passen?

Eine Kursseite enthält im Browser-Tab den Titel „Webentwicklung“, im Hauptbereich einen Stundenplan und am Seitenende eine Kontaktadresse.

- [ ] a) Der Titel für den Browser-Tab gehört in das `<title>`-Element.
- [ ] b) Der Stundenplan gehört in den `<head>`, weil er der wichtigste Inhalt ist.
- [ ] c) Die Kontaktadresse am Seitenende kann in einem `<footer>` stehen.
- [ ] d) `<main>` kennzeichnet den Hauptinhalt der Seite.

### 3. Welcher Absatz bekommt welche Farbe?

```html
<section class="kurs">
    <p class="info">Treffpunkt im Labor</p>
</section>
<p class="info">Bitte Laptop mitbringen</p>
```

```css
.kurs .info { color: green; }
.info       { color: blue; }
```

- [ ] a) „Treffpunkt im Labor“ erscheint blau, weil die blaue Regel zuletzt steht.
- [ ] b) „Bitte Laptop mitbringen“ erscheint blau.
- [ ] c) Beide Absätze werden vom Selektor `.info` erfasst.
- [ ] d) `.kurs .info` ist spezifischer als `.info`.

### 4. Was passiert beim Bedienen eines Links?

```css
a:hover { color: red; }
a:focus { background-color: yellow; }
```

- [ ] a) Springst du mit der Tabulatortaste auf den Link, erhält er einen gelben Hintergrund.
- [ ] b) Der Link kann gleichzeitig rote Schrift und einen gelben Hintergrund haben.
- [ ] c) `:focus` trifft ausschließlich zu, solange sich der Mauszeiger über dem Link befindet.
- [ ] d) Nach dem ersten Besuch bleibt der Link wegen `:hover` dauerhaft rot.

### 5. Welcher Teil der Überschrift ändert sich?

```html
<h2 class="neu">Robotik</h2>
<h2>Fotografie</h2>
```

```css
h2.neu::after { content: " ★"; }
h2::first-letter { color: blue; }
```

- [ ] a) Vor „Robotik“ erscheint ein Stern.
- [ ] b) Auch „Fotografie“ erhält einen Stern.
- [ ] c) Die Buchstaben „R“ und „F“ erscheinen blau.
- [ ] d) Hinter „Robotik“ erscheint ein Stern.

### 6. Wie wirkt die Hintergrundfarbe?

Ein Hinweis liegt auf einer weißen Seite. Für ihn gilt `background-color: rgba(0, 0, 255, 0.25)`.

- [ ] a) Die ersten drei Werte legen Blau als Farbe fest.
- [ ] b) Der Hintergrund des Hinweises ist zu 25 % deckend.
- [ ] c) Auch die Schrift des Hinweises ist durch diese Regel nur zu 25 % deckend.
- [ ] d) Änderst du ausschließlich den letzten Wert auf `1`, wird der blaue Hintergrund vollständig deckend.

### 7. Wie groß werden Schrift und Abstand?

Die Wurzelschriftgröße beträgt `16px`. Für einen Button gilt `font-size: 1.25rem; padding: 0.5em;`.

- [ ] a) Die Schriftgröße des Buttons beträgt `20px`.
- [ ] b) Das Padding beträgt `8px` pro Seite.
- [ ] c) Das Padding beträgt `10px` pro Seite.
- [ ] d) Verdoppelt sich die Wurzelschriftgröße, bleibt die Schrift des Buttons bei `20px`.

### 8. Wie breit ist die Infobox?

```css
.info {
    box-sizing: border-box;
    width: 240px;
    padding: 12px;
    border: 2px solid black;
}
```

- [ ] a) Zwischen den äußeren Rahmenkanten misst die Box `268px`.
- [ ] b) Zwischen den äußeren Rahmenkanten misst die Box `240px`.
- [ ] c) Für den Inhalt bleiben horizontal `212px`.
- [ ] d) Bei `box-sizing: content-box` würde die Box mit denselben Werten zwischen den äußeren Rahmenkanten `268px` messen.

### 9. Welche Formulardaten werden übertragen?

```html
<form action="/suche" method="get">
    <label for="begriff">Suchbegriff</label>
    <input id="begriff" name="q" value="CSS">
    <button type="submit">Suchen</button>
</form>
```

Das Formular wird mit dem vorgegebenen Wert abgeschickt.

- [ ] a) In der URL steht der Parameter `q=CSS`.
- [ ] b) Ein Klick auf „Suchbegriff“ fokussiert das zugehörige Eingabefeld.
- [ ] c) Der Server erhält `begriff=CSS`, weil `id` den Namen des Parameters festlegt.
- [ ] d) Entfernst du nur `name="q"`, wird der Wert dieses Eingabefelds weiterhin übertragen.

### 10. Worauf bezieht sich die Breite?

Der Viewport ist `1000px` breit. Ein normaler Block liegt direkt in einem Container mit `600px` Inhaltsbreite. Der Block hat weder Padding noch Rahmen.

- [ ] a) Mit `width: 50%` wird der Block `500px` breit.
- [ ] b) Mit `width: 50vw` wird der Block `300px` breit.
- [ ] c) Mit `width: 50%` wird der Block `300px` breit.
- [ ] d) Mit `width: 50vw` wird der Block `500px` breit.

### 11. Freitextaufgabe – Eine Kursanmeldung gestalten (15 Punkte)

Für die Kursseite soll ein kleines Anmeldeformular entstehen. Schreibe das **HTML und CSS** und beantworte die Rechenfrage.

1. **Formular (6 P)** – Erstelle ein Formular, das seine Daten per `POST` an `/anmeldung` sendet. Es enthält ein E-Mail-Feld mit klickbarer Beschriftung. Die Adresse muss für das Absenden verpflichtend sein und unter dem Namen `email` übertragen werden.
2. **Kurswahl (3 P)** – Ergänze ein Dropdown mit den Optionen „Robotik“ und „Fotografie“. Die Auswahl soll unter dem Namen `kurs` übertragen werden. Ergänze einen Button zum Absenden.
3. **Tastaturbedienung (3 P)** – Gib dem Formular die Klasse `anmeldung`. Schreibe eine CSS-Regel, die das E-Mail-Feld in diesem Formular hellgelb hinterlegt, sobald es den Fokus hat.
4. **Einheiten (3 P)** – Der Absende-Button hat `font-size: 1.5rem` und `padding: 0.5em`. Die Wurzelschriftgröße beträgt `16px`. Berechne die Schriftgröße und das Padding pro Seite in Pixeln. Gib für beide Werte den Rechenweg an.
