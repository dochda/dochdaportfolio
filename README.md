# dochdaportfolio — Digitaler Neustart · Template-Hub

> Interne Vorschau-Plattform für Branchen-Templates und Kunden-Previews.  
> Erstellt von **Dominik C. Daniels** · Digitaler Neustart

---

## 📁 Ordnerstruktur

```
dochdaportfolio/
│
├── index.html                        ← Übersichtsseite (GitHub Pages Root)
│
├── templates/
│   ├── handwerker/
│   │   └── index.html                ← Template: Handwerker & Monteure
│   ├── arzt/
│   │   └── index.html                ← Template: Arzt & Praxis
│   └── allgemein/
│       └── index.html                ← Template: Allgemein / Gewerbe
│
└── kunden/
    ├── [kundenname-branche]/
    │   └── index.html                ← Kunden-Preview
    └── ...
```

---

## 🚀 GitHub Pages aktivieren

1. Repository → **Settings** → **Pages**
2. Branch: `main`, Ordner: `/ (root)`
3. Speichern → URL: `https://dochda.github.io/dochdaportfolio/`

---

## ➕ Neuen Kunden anlegen

1. Ordner anlegen: `kunden/[vorname-nachname-branche]/`
2. Fertige Preview-HTML hinein als `index.html`
3. In `index.html` (Root) die Zeile im Kunden-Bereich kopieren und anpassen:

```html
<a href="kunden/mustermann-sanitaer/index.html" class="customer-row">
  <div class="customer-initials">MS</div>
  <div class="customer-info">
    <div class="customer-name">Mustermann Sanitär GmbH</div>
    <div class="customer-detail">Handwerker · Kassel · Erstellt 01.04.2025</div>
  </div>
  <div class="customer-arrow">›</div>
</a>
```

4. Commit & Push → sofort live.

---

## 🎨 Branchen & Styleguides

| Branche | Farbe | Fonts | Einsatz |
|---|---|---|---|
| Handwerker | Orange `#F07030` | Montserrat | SHK, Elektriker, KFZ, Schreiner … |
| Arzt / Praxis | Blau `#1A6FC4` | Lora + Poppins | Allgemein-, Fach-, Zahnarzt … |
| Allgemein | Grün `#2C5F2E` | Syne + Lora | Alle anderen Gewerbetreibenden |

---

## 📋 Namens-Konvention für Kunden-Ordner

```
kunden/[nachname]-[branche]/
```

Beispiele:
- `kunden/mustermann-sanitaer/`
- `kunden/mueller-zahnarzt/`
- `kunden/schmidt-elektriker/`

Nur Kleinbuchstaben, keine Leerzeichen, Bindestriche statt Unterstriche.

---

*Alle Pages sind mobile-first, Framer-kompatibles HTML, ohne WordPress.*
