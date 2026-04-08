# 🃏 Royal Flush – Poker Hand Validator

Eine funktionale JavaScript-Bibliothek zur Validierung und Analyse von Pokerhänden – entstanden als Praxisprojekt im Rahmen der Frontend Developer Zertifizierung JavaScript.

---

## ✨ Besonderheiten

> 🧱 **Funktionale Architektur** – alle Funktionen sind pure functions ohne Seiteneffekte, aufeinander aufgebaut vom Einfachen zum Komplexen

> 🔗 **Funktionskomposition** – `isRoyalFlush` baut auf `isStraightFlush`, das auf `isFlush` und `isStraight` aufbaut – keine Logik wird doppelt geschrieben

> 🃏 **Clevere Straight-Erkennung** – die sortierten Kartennamen werden als String in `NAMES.join()` gesucht – elegant und ohne Schleife

> ⚖️ **Gewichtete Kartensortierung** – `compareCards` kombiniert Namens- und Farbindex zu einer einzigen Zahl für stabiles Sortieren nach Name und Farbe

> 🛡️ **Vollständige Eingabevalidierung** – `isValidCard` und `isValidHand` prüfen jeden Eingabewert bevor eine Funktion weiterarbeitet

---

## 🃏 Funktionen

| Funktion | Beschreibung |
|----------|-------------|
| `toName(card)` | Gibt den Kartennamen zurück (alles außer letztem Zeichen) |
| `toSuit(card)` | Gibt die Kartenfarbe zurück (letztes Zeichen) |
| `isValidCard(card)` | Prüft ob eine Karte gültig ist |
| `isValidHand(hand)` | Prüft ob eine Hand 5 gültige Karten enthält |
| `sortHand(hand)` | Gibt eine sortierte Kopie der Hand zurück |
| `isFlush(hand)` | Prüft ob alle Karten die gleiche Farbe haben |
| `isStraight(hand)` | Prüft ob die Karten eine aufeinanderfolgende Sequenz bilden |
| `isStraightFlush(hand)` | Prüft ob die Hand Flush und Straight gleichzeitig ist |
| `isRoyalFlush(hand)` | Prüft ob die Hand ein Royal Flush ist (10 bis Ass, gleiche Farbe) |

---

## 📁 Projektstruktur

```
/
└── js/
    └── script.js
```

---

## 🛠️ Technologien

- **JavaScript (ES6+)** – Pure Functions, Arrow Functions, Array-Destrukturierung, `at()`, `slice()`, `includes()`, `every()`, `map()`, `sort()`, `join()`, `indexOf()`

---

## 📚 Kontext

Teil der **Softwareentwicklerin Frontend Javascript Zertifizierung** bei GFN (extern zertifiziert durch WPI), März – Juni 2026.
