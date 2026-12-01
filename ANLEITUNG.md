# Grand Casino – Anleitung

Das ganze Spiel steckt in **einer Datei: `index.html`**.
Du musst nur zwei Dinge erledigen:

1. Ein kostenloses Firebase-Projekt anlegen und deine Zugangsdaten an **einer** Stelle in `index.html` eintragen (Teil A).
2. Die Datei bei GitHub Pages hochladen (Teil B).

Rechne mit etwa 15 Minuten. Kosten entstehen keine.

---

## Teil A – Firebase einrichten (die Echtzeit-Verbindung)

### A1. Projekt anlegen
1. Öffne **https://console.firebase.google.com** und melde dich mit einem Google-Konto an (z. B. Gmail).
2. Klicke auf **„Projekt erstellen“** (englisch: *Create a project*).
3. Gib einen Namen ein, z. B. `grand-casino` → **Weiter**.
4. Bei **Google Analytics**: den Schalter **ausschalten** (wird nicht gebraucht) → **Projekt erstellen**.
5. Kurz warten, dann auf **Weiter** klicken. Jetzt siehst du die Projektübersicht.

### A2. Realtime Database einschalten
1. Klicke links im Menü auf **„Erstellen“** (*Build*) → **„Realtime Database“**.
   (Falls du das Menü nicht siehst: oben links auf die drei Striche ☰ tippen.)
2. Klicke auf **„Datenbank erstellen“** (*Create Database*).
3. Standort: **„Belgien (europe-west1)“** auswählen → **Weiter**.
4. Wähle **„Im gesperrten Modus starten“** (*Start in locked mode*) → **Aktivieren**.
5. Ganz oben siehst du jetzt eine Adresse wie
   `https://grand-casino-1234-default-rtdb.europe-west1.firebasedatabase.app/`
   Die brauchst du gleich vielleicht noch – lass das Fenster offen.

### A3. Sicherheitsregeln einstellen
1. Klicke in der Realtime Database oben auf den Reiter **„Regeln“** (*Rules*).
2. Markiere den gesamten Text im Feld und lösche ihn.
3. Kopiere den folgenden Text hinein (komplett, mit allen Klammern):

```json
{
  "rules": {
    ".read": false,
    ".write": false,
    "rooms": {
      ".read": "query.orderByChild == 'meta/active' && query.limitToFirst <= 25",
      ".indexOn": ["meta/active"],
      "$code": {
        ".read": true,
        ".write": true,
        ".validate": "$code.matches(/^[0-9]{4}$/)",
        "emotes": { ".indexOn": ["ts"] }
      }
    }
  }
}
```

4. Klicke auf **„Veröffentlichen“** (*Publish*).

Damit darf jeder, der die Seite öffnet, nur in Spielräume mit 4-stelligem Code schreiben – sonst nichts. Die Zeilen mit `meta/active` erlauben dem Spiel, Räume ohne Aktivität seit 24 Stunden automatisch zu löschen.

### A4. Deine Zugangsdaten holen
1. Klicke links oben auf das **Zahnrad ⚙️** neben „Projektübersicht“ → **„Projekteinstellungen“**.
2. Scrolle im Reiter **„Allgemein“** ganz nach unten zu **„Meine Apps“**.
3. Klicke auf das Symbol **`</>`** (Web).
4. App-Spitzname: z. B. `casino`. Das Häkchen bei „Firebase Hosting“ **nicht** setzen → **„App registrieren“**.
5. Es erscheint ein Code-Kasten. Darin steht ein Block, der so aussieht:

```js
const firebaseConfig = {
  apiKey: "AIza...",
  authDomain: "grand-casino-1234.firebaseapp.com",
  databaseURL: "https://grand-casino-1234-default-rtdb.europe-west1.firebasedatabase.app",
  projectId: "grand-casino-1234",
  storageBucket: "grand-casino-1234.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abc123"
};
```

6. Markiere genau diesen Block – von `const firebaseConfig = {` bis einschließlich `};` – und kopiere ihn (Strg + C).
   Die anderen Zeilen im Kasten (`import …`, `initializeApp …`) brauchst du **nicht**.

### A5. Zugangsdaten in die index.html eintragen (die EINZIGE Stelle)
1. Rechtsklick auf `index.html` → **„Öffnen mit“** → **„Editor“** (Notepad).
2. Drücke **Strg + F** und suche nach `HIER_EINFUEGEN`.
3. Du landest in diesem Block (darüber steht ein großer Kasten aus `#`-Zeichen mit „FIREBASE-KONFIGURATION“):

```js
const firebaseConfig = {
  apiKey: "HIER_EINFUEGEN",
  authDomain: "HIER_EINFUEGEN",
  databaseURL: "HIER_EINFUEGEN",
  projectId: "HIER_EINFUEGEN",
  storageBucket: "HIER_EINFUEGEN",
  messagingSenderId: "HIER_EINFUEGEN",
  appId: "HIER_EINFUEGEN"
};
```

4. Markiere diesen Block von `const firebaseConfig = {` bis `};` und füge deinen kopierten Block darüber ein (Strg + V).
5. **Wichtig:** Prüfe, ob in deinem Block eine Zeile `databaseURL: "https://…"` steht.
   Falls **nicht**, füge sie selbst ein, z. B. direkt unter der `authDomain`-Zeile:
   `  databaseURL: "https://DEINE-ADRESSE-AUS-SCHRITT-A2.firebasedatabase.app",`
   (Adresse aus Schritt A2.5 nehmen, ohne den Schrägstrich am Ende, mit Komma am Zeilenende.)
6. Speichern mit **Strg + S**.

> Keine Sorge: Der `apiKey` ist bei Firebase kein Geheimnis, er darf öffentlich in einer Webseite stehen. Geschützt wird die Datenbank durch die Regeln aus A3.

---

## Teil B – Auf GitHub Pages hochladen

1. Öffne **https://github.com** und lege ein kostenloses Konto an (**Sign up**) bzw. melde dich an.
2. Oben rechts auf **„+“** → **„New repository“**.
3. *Repository name*: z. B. `casino`. Auswahl **Public** lassen. Unten **„Create repository“** klicken.
4. Auf der neuen Seite auf den Link **„uploading an existing file“** klicken.
5. Ziehe deine `index.html` in das Fenster (oder „choose your files“ klicken und sie auswählen).
6. Unten auf **„Commit changes“** klicken.
7. Oben im Repository auf **„Settings“** (Zahnrad) → links auf **„Pages“**.
8. Unter **„Build and deployment“** → *Source*: **„Deploy from a branch“**.
   *Branch*: **`main`** und daneben **`/ (root)`** wählen → **Save**.
9. 1–2 Minuten warten und die Seite neu laden. Oben erscheint:
   **„Your site is live at https://DEIN-NAME.github.io/casino/“** – das ist eure Spiel-Adresse.

**Später etwas ändern?** Im Repository **„Add file“ → „Upload files“** → neue `index.html` hineinziehen → „Commit changes“. Nach 1–2 Minuten ist die neue Version online (auf dem iPad evtl. einmal neu laden).

---

## Spielen

1. Jeder öffnet die Adresse auf seinem iPad in **Safari** und hält das iPad **quer**.
   Tipp: Teilen-Symbol → **„Zum Home-Bildschirm“** – dann startet es wie eine App im Vollbild.
2. Einer gibt seinen Namen ein und tippt **„Raum erstellen“** → ein 4-stelliger Code erscheint.
3. Die anderen geben ihren Namen und den Code ein → **„Beitreten“**.
4. Der Host (👑) wählt Spiel, Startchips, Bots an/aus und die Anzahl der Plätze → **„Spiel starten“**.

**Gut zu wissen**
- **Ton:** wird nach dem ersten Antippen aktiviert. Oben rechts 🔊/🔇 zum Umschalten. Kein Ton? Lautstärke am iPad prüfen.
- **Emojis** 👍😂😱🔥💀 oben in der Mitte, **Chat** über 💬.
- **🎥 Überblick / 🎥 Mein Platz** (oben rechts): schaltet die 3D-Kamera um – vom eigenen Platz aus oder schräg von oben auf den ganzen Tisch. Die Wahl merkt sich das iPad.
- **Karten groß** (Knopf neben deinen Karten): zeigt deine eigenen Karten groß in der Mitte. Finger bewegen kippt sie leicht, Antippen schließt die Ansicht. Nur du siehst das – die anderen bekommen davon nichts mit.
- **🏁** (nur Host): Spiel beenden und Rangliste zeigen. Danach „Neues Spiel“ → zurück in die Lobby.
- **Verbindung weg / iPad gesperrt:** Nach ca. 8 Sekunden spielt bei Blackjack ein Bot für dich weiter, bei Poker wird automatisch geschoben bzw. gepasst. Wer die Seite wieder öffnet, tippt „Zurück an den Tisch“.
- **Host geht weg:** Nach einigen Sekunden übernimmt automatisch der Spieler, der am längsten im Raum ist.
- Wer seine Zeit (Blackjack 25 s, Poker 30 s) verstreichen lässt, „hält“ bzw. „schiebt/passt“ automatisch.
- Poker: Die Blinds steigen alle 10 Hände, damit das Spiel ein Ende findet.
- Blackjack: 6 Decks, Dealer schaut bei Ass/Zehn nach Blackjack, Verdoppeln auch nach Teilen, geteilte Asse bekommen nur eine Karte, bis zu 4 Hände. Versicherung gibt es nicht.
- Es wird nichts dauerhaft gespeichert, und es geht nur um Spielchips.
- **Aufräumen:** Verlässt der letzte echte Spieler den Raum über 🚪/„Verlassen“, wird der Raum gelöscht. Räume, in denen 24 Stunden lang niemand war (z. B. weil alle Safari einfach geschlossen haben), löscht das Spiel automatisch, sobald jemand einen neuen Raum erstellt.

**Grenzen (ehrlich gesagt)**
- Max. 6 Spieler pro Raum. Beitreten geht nur in der Lobby (wer rausfliegt oder neu lädt, kommt aber wieder an seinen Platz).
- Die Karten der anderen werden auf deinem iPad nie angezeigt. Technisch versierte Leute könnten sie aber mit Entwickler-Werkzeugen aus der Datenbank lesen – für einen Spieleabend unter Freunden reicht das völlig.
- Der kostenlose Firebase-Plan reicht für viele Spieleabende (grob 50+ Stunden Spielzeit pro Monat bei 6 Spielern).

**Fehlermeldungen**
- „Firebase ist noch nicht eingerichtet“ → Teil A5 nochmal prüfen (steht noch `HIER_EINFUEGEN` drin? fehlt `databaseURL`?).
- „Zugriff verweigert“ → Regeln aus A3 nicht veröffentlicht oder falsch kopiert.
- Seite bleibt leer → in `index.html` beim Einfügen ein Komma oder eine Klammer gelöscht? Block nochmal sauber ersetzen.
