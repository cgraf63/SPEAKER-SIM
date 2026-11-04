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
| SICA 8S2,5CP | 8″ Bass, 8 Ω | 54 Hz | 0,33 | 18,6 L | 214 cm² | 5,0 mm |

Werte nach Herstellerdatenblatt (via loudspeakerdatabase.com).

## Modell und Grenzen

Klassisches Thiele-Small-Ersatzschaltbild mit Schwingspuleninduktivität, Gehäuseleckverlusten (QL) und Rohrverlusten, Abstrahlung in den Halbraum (2π) in 1 m.
Nicht enthalten: Baffle-Step, Raumeinfluss, Membranaufbruch, Hochtöner, Nichtlinearitäten. Oberhalb ca. 500 Hz nur als Trend lesen.
