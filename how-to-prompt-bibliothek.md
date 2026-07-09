# How-To: Erstelle deine eigene Prompt-Bibliothek mit GitHub

> **Ein praxisnaher Leitfaden für alle, die KI-Prompts strukturiert verwalten und versionieren möchten – ganz ohne Programmierkenntnisse.**

---

# Warum eine Prompt-Bibliothek?

Vielleicht kennst du das bereits:

- Ein Prompt liegt irgendwo in einem Chat.
- Ein anderer wurde in einer Word-Datei gespeichert.
- Ein Kollege hat ihn noch einmal angepasst.
- Auf dem Desktop liegen mehrere Versionen mit Namen wie:

```text
Prompt_final.md
Prompt_final_v2.md
Prompt_final_final.md
Prompt_final_final_neu.md
```

Nach kurzer Zeit weiß niemand mehr:

- Welche Version ist aktuell?
- Wer hat etwas geändert?
- Warum wurde etwas geändert?
- Welche Version war eigentlich die beste?

Eine Prompt-Bibliothek löst genau dieses Problem.

Sie sorgt dafür, dass alle Prompts zentral gespeichert, gemeinsam gepflegt und nachvollziehbar weiterentwickelt werden.

---

# Warum GitHub?

GitHub ist vielen als Plattform für Softwareentwicklung bekannt.

Tatsächlich eignet sich GitHub aber genauso gut für Dokumente.

Du kannst dort:

- Dateien speichern
- Änderungen nachvollziehen
- Frühere Versionen wiederherstellen
- Gemeinsam mit anderen arbeiten
- Wissen langfristig sichern

Du musst dafür **nicht programmieren können**.

Denke einfach an GitHub als einen digitalen Aktenordner mit automatischer Versionsverwaltung.

---

# Das Prinzip der Versionsverwaltung

Statt immer neue Dateien anzulegen, arbeitest du immer an derselben Datei weiter.

GitHub merkt sich jede einzelne Änderung automatisch.

Dadurch kannst du jederzeit sehen:

- wer etwas geändert hat,
- wann etwas geändert wurde,
- warum die Änderung vorgenommen wurde,
- und bei Bedarf zu einer älteren Version zurückkehren.

---

# Schritt 1 – Erstelle ein GitHub-Konto

Öffne die GitHub-Webseite:

https://github.com

Klicke anschließend auf **Sign up**.

Für die Registrierung benötigst du:

- eine E-Mail-Adresse
- einen Benutzernamen
- ein Passwort

Bestätige anschließend deine E-Mail-Adresse.

Fertig.

---

# Schritt 2 – Erstelle dein erstes Repository

Ein **Repository** ist einfach ein Ordner.

In diesem Ordner werden später deine Prompts gespeichert.

Nach dem Login klickst du oben rechts auf `+` und anschließend auf `New repository`.

## Repository-Name

`ki-prompt-bibliothek`

## Beschreibung

> Zentrale Bibliothek für freigegebene KI-Prompts inklusive Versionsverwaltung und gemeinsamer Weiterentwicklung.

## Sichtbarkeit

Für Unternehmen empfiehlt sich **Private**.

## README

Aktiviere die Option **Add a README file** und klicke anschließend auf **Create repository**.

---

# Schritt 3 – Lege eine sinnvolle Struktur an

```text
Prompt-Bibliothek
│
├── Vertrieb
├── Marketing
├── Personal
├── Entwicklung
└── Archiv
```

---

# Schritt 4 – Erstelle deinen ersten Prompt

Nutze **Add file → Create new file** und vergib einen aussagekräftigen Dateinamen, z. B.:

```text
Marketing/SEO-Landingpage.md
```

---

# Schritt 5 – Dokumentiere deinen Prompt

````markdown
# Titel

## Zweck

## Ziel

## Voraussetzungen

## Prompt

...

## Hinweise

## Version

1.0
````

---

# Schritt 6 – Speichere deine Änderung

Klicke auf **Commit changes**.

Ein Commit bedeutet:

> "Ich möchte diese Änderung dauerhaft speichern."

---

# Schritt 7 – Änderungen nachvollziehen

GitHub speichert jede Änderung automatisch.

Du kannst jederzeit nachvollziehen:

- Wer etwas geändert hat
- Wann etwas geändert wurde
- Welche Inhalte geändert wurden

---

# Schritt 8 – Frühere Versionen ansehen

Frühere Versionen bleiben erhalten und können jederzeit wiederhergestellt werden.

---

# Die vier wichtigsten Begriffe

| Begriff | Bedeutung |
|----------|-----------|
| Repository | Gemeinsamer Ordner |
| Datei | Ein einzelner Prompt |
| Commit | Änderung speichern |
| Versionsverlauf | Historie aller Änderungen |

---

# Weiterführende Informationen

- https://docs.github.com/de
- https://skills.github.com
- https://docs.github.com/de/get-started/start-your-journey/hello-world

---

# Fazit

GitHub ist nicht nur ein Werkzeug für Entwickler. Richtig eingesetzt wird es zu einer zentralen Wissensplattform für dein Unternehmen. Mit einer strukturierten Prompt-Bibliothek kannst du Wissen dauerhaft sichern, Änderungen nachvollziehen und gemeinsam hochwertige KI-Prompts entwickeln.
