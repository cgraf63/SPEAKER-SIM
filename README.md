# SPEAKER-SIM

Gehäusesimulation für Lautsprecher im Browser – eine einzige HTML-Datei, ohne Installation.

**Öffnen:** `index.html` herunterladen und im Browser öffnen, oder GitHub Pages aktivieren (Settings → Pages → Branch `main`, Ordner `/`).

## Was sie kann

- Zwei Kanäle: **Top** und **Bass**, jeweils in eigenem Gehäuse (geschlossen oder Bassreflex)
- Systemsumme Top + Bass, phasenrichtig, mit aktiver Weiche (Hoch-/Tiefpass 12 dB Butterworth oder 24 dB Linkwitz-Riley), Pegel, Delay, Polarität
- Diagramme: Frequenzgang, Maximalpegel (Xmax / thermisch), Membranauslenkung, Impedanz, Luftgeschwindigkeit im Rohr, Gruppenlaufzeit
- Rohrlänge, Bruttovolumen, Qtc/Fc, Warnungen bei Xmax- oder Rohrgeschwindigkeits-Überschreitung
- Gehäusevorschläge aus den T/S-Werten (Qtc 0,71, QB3, größer, tief)
- Mehrere Treiber pro Kanal (je eigenes Gehäuse, +6 dB pro Verdopplung)
- Eigene Treiber anlegen und im Browser speichern
- Setups als JSON-Datei speichern, laden oder als Text kopieren

## Neuen Treiber eintragen

Kanal wählen → im Treiber-Menü „Neuer Treiber“ → unter „Treiberparameter (T/S)“ die Datenblattwerte eintragen:
Fs, Qms, Qes, Vas, Re, Le, Sd, Xmax, Pmax, Znenn, Treibervolumen. Dann „Als eigenen Treiber speichern“ und einen Gehäusevorschlag anklicken.

Feste Bibliothek erweitern: in `index.html` den Block `BUILTIN` um einen Eintrag ergänzen.

## Mitgelieferte Treiber

| Treiber | Typ | Fs | Qts | Vas | Sd | Xmax |
|---|---|---|---|---|---|---|
| B&C 6FHX51 | 6,5″ Koax, 8 Ω | 85 Hz | 0,37 | 5,0 L | 132 cm² | 5,7 mm |
| SICA 8S2,5CP | 8″ Kickbass, 8 Ω | 54 Hz | 0,33 | 18,6 L | 214 cm² | 5,0 mm |
| FaitalPRO 12RS1066 | 12″ Sub, Neo, 8 Ω | 42 Hz | 0,33 | 29,5 L | 476 cm² | 12,45 mm |
| FaitalPRO 12XL1200 | 12″ Sub, Neo, 8 Ω | 50 Hz | 0,42 | 25 L | 518 cm² | 12,45 mm |
| FaitalPRO 12FX600 | 12″ Sub, Neo, 8 Ω | 48 Hz | 0,24 | 39 L | 500 cm² | 9,9 mm |
| B&C 12TBX100 | 12″ Sub, Ferrit, 8 Ω | 42 Hz | 0,26 | 37,5 L | 531 cm² | 9,0 mm |

Werte nach Herstellerdatenblatt (via loudspeakerdatabase.com und Hersteller-PDFs).

## Standard-Setup (kompaktes PA, house-tauglich)

- **Top:** B&C 6FHX51, Bassreflex 8 L netto / 66 Hz, 1 Rohr 5,5 cm, Hochpass 24 dB LR bei 100 Hz, 150 W
- **Bass:** FaitalPRO 12RS1066, Bassreflex 50 L netto (ca. 62 L brutto) / 44 Hz, Portfläche ca. 190 cm² (z. B. 2 × 11 cm Rohr oder Schlitz 38 × 5 cm), ca. 50 cm lang, Subsonic 24 dB LR bei 35 Hz, Tiefpass 24 dB LR bei 100 Hz, 1000 W
- Ergebnis (Halbraum, 1 m): Bass ca. 119 dB bei 45 Hz und 120 dB bei 50 Hz, Top ca. 115 dB. Weiche summiert bei normaler Polarität ohne Einbruch.

## Modell und Grenzen

Klassisches Thiele-Small-Ersatzschaltbild mit Schwingspuleninduktivität, Gehäuseleckverlusten (QL) und Rohrverlusten, Abstrahlung in den Halbraum (2π) in 1 m.
Nicht enthalten: Baffle-Step, Raumeinfluss, Membranaufbruch, Hochtöner, Nichtlinearitäten. Oberhalb ca. 500 Hz nur als Trend lesen.
