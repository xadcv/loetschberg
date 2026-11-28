# LÖTSCHBERG

## English

Lötschberg is a geometric display face drawn from Swiss locomotive lettering. Its construction is direct and mechanical, but not rigid. Round counters, open joins, and measured spacing keep the family readable as it moves from narrow and light to wide and black.

> LÖTSCHBERG<br>
> BERN 151<br>
> GÖPPENSTEIN · KANDERSTEG · BRIG

[Open the interactive specimen](index.html)

### Two continuous axes

| Axis | Range | Default |
|---|---:|---:|
| Weight `wght` | 100–900 | 400 |
| Width `wdth` | 75–125 | 100 |

Twelve exact masters anchor Thin, Regular, Bold, and Black at Condensed, Normal, and Expanded widths. Every position between them remains live.

### Four forms

| Handdrawn `ss01` | Extruded `ss02` | Result |
|---:|---:|---|
| Off | Off | Regular |
| On | Off | Handdrawn |
| Off | On | Extruded colour |
| On | On | Handdrawn with depth |

Handdrawn loosens the outline without changing the designspace. Extruded adds a COLRv1 face, two wall colours, clipped hatching, and a keyline.

### Character specimen

```text
ABCDEFGHIJKLMNOPQRSTUVWXYZ
abcdefghijklmnopqrstuvwxyz
0123456789

ÄÖÜ ÀÁÂÃÅ Æ Ç ÈÉÊË ÌÍÎÏ Ñ ÒÓÔÕØ ÙÚÛ Ý Þ ß
äöü àáâãå æ ç èéêë ìíîï ñ òóôõø ùúû ýÿ þ

.,:;!? ¡¿ " ' () [] {} / \ + − × ÷ = % & @
```

### Colour

| Role | Value |
|---|---|
| Ochre face | `#E2A250` |
| Bronze wall | `#B07A41` |
| Charcoal wall and hatch | `#3A332A` |
| Face keyline | `#2A2016` |
| Suggested coach background | `#783F35` |

### Choose a file

| File | Use |
|---|---|
| `Loetschberg-Regular-VF[wght,wdth].ttf` | Local use and Figma |
| `Loetschberg-VF.woff2` | Complete colour webfont |
| `Loetschberg-VF.woff` | WOFF web fallback |
| `Loetschberg-VF[wght,wdth].ttf` | Desktop software with variable COLRv1 support |
| `Loetschberg-Text-VF[wght,wdth].otf` | Monochrome CFF2 text work |
| `Loetschberg-1.0.4.zip` | Complete release |

For Figma, install only the Regular TTF. It uses the same visible face geometry and spacing as the webfont across both axes, with overlapping construction pieces joined for reliable local rendering. Extruded remains in the colour TTF and webfonts.

### Release 1.0.4

Every glyph was checked at all twelve sources, in both families and with the extrusion on.

- Stems, bowls, bars, and diagonals now follow one stroke model, so a joint that is clean at Regular stays clean at every weight and width. The `6`, `7`, `9`, `4`, `5`, and the lowercase bowls no longer step or bulge away from Regular.
- Round letters keep their height at every weight. Heavy cuts grow into the counter instead of past the cap and x-height.
- Extrusion walls follow each junction as it moves. No wall is missing or wound against its neighbour at any source.
- Lowercase accents clear their letters, dots keep pace with the stem, and the `@` tail joins its spiral.

### Source and licence

The generator, tests, font sources, and release files are at [github.com/xadcv/loetschberg](https://github.com/xadcv/loetschberg). The live specimen is at [xadcv.github.io/loetschberg](https://xadcv.github.io/loetschberg/).

Lötschberg is released under the [SIL Open Font License 1.1](LICENSE). Copyright © 2026 ADCV.

- You may use the fonts in personal and commercial work, embed them in documents, apps, and websites, and bundle them with software.
- You may modify the fonts and redistribute the result.
- Every copy must carry the copyright notice and the licence.
- Modified versions must stay under the same licence. The fonts may not be sold on their own.
- No Reserved Font Name is declared, so a modified version may keep the name Lötschberg.
- The licence also covers the generator, the build scripts, and the UFO sources in the repository. The OFL counts them as part of the Font Software.
- Documents and artwork made with the fonts are not bound by the licence.

---

## Schwiizerdütsch

Lötschberg isch e geometrischi Displayschrift nach Schwiizer Lokomotiv-Beschriftige. D Konstruktion isch direkt und mechanisch, aber nöd starr. Rundi Innenrüüm, offeni Verbindige und abgstimmti Abständ halted d Familie läsbar, vom schmale Thin bis zum breite Black.

> LÖTSCHBERG<br>
> BÄRN 151<br>
> GÖPPENSTEIN · KANDERSTEG · BRIG

[S interaktive Schriftmuster ufmache](index.html?lang=gsw-CH)

### Zwei stufelosi Achse

| Achse | Bereich | Standard |
|---|---:|---:|
| Gwicht `wght` | 100–900 | 400 |
| Breiti `wdth` | 75–125 | 100 |

Zwölf exakti Masters verankered Thin, Regular, Bold und Black i de Breite Condensed, Normal und Expanded. Jede Punkt dazwüsche bliibt live.

### Vier Forme

| Handdrawn `ss01` | Extruded `ss02` | Resultat |
|---:|---:|---|
| Us | Us | Regular |
| Ii | Us | Handdrawn |
| Us | Ii | Extrudierti Farbschrift |
| Ii | Ii | Handzeichnet mit Tüüfi |

Handdrawn lockeret de Umriss, ohni de Designspace z ändere. Extruded ergänzt e COLRv1-Vordersite, zwei Wandfarbe, abgschnittni Schraffure und e Keyline.

### Zeichemuster

```text
ABCDEFGHIJKLMNOPQRSTUVWXYZ
abcdefghijklmnopqrstuvwxyz
0123456789

ÄÖÜ ÀÁÂÃÅ Æ Ç ÈÉÊË ÌÍÎÏ Ñ ÒÓÔÕØ ÙÚÛ Ý Þ ß
äöü àáâãå æ ç èéêë ìíîï ñ òóôõø ùúû ýÿ þ

.,:;!? ¡¿ " ' () [] {} / \ + − × ÷ = % & @
```

### Farbe

| Rolle | Wert |
|---|---|
| Ocker-Vordersite | `#E2A250` |
| Bronze-Wand | `#B07A41` |
| Anthrazit-Wand und Schraffur | `#3A332A` |
| Keyline vo de Vordersite | `#2A2016` |
| Empfohlene Wagenbruun-Hintergrund | `#783F35` |

### D richtig Datei

| Datei | Für was |
|---|---|
| `Loetschberg-Regular-VF[wght,wdth].ttf` | Lokali Apps und Figma |
| `Loetschberg-VF.woff2` | Kompletti Farb-Webschrift |
| `Loetschberg-VF.woff` | WOFF-Fallback fürs Web |
| `Loetschberg-VF[wght,wdth].ttf` | Desktop-Software mit variabler COLRv1-Unterstützig |
| `Loetschberg-Text-VF[wght,wdth].otf` | Monochromi CFF2-Textarbeit |
| `Loetschberg-1.0.4.zip` | Kompletts Release |

Für Figma installiersch nume d Regular-TTF. Si nutzt über beidi Achse die gliich sichtbari Forme und Abständ wie d Webschrift. Überlappendi Konstruktionsteili sind für zuverlässigs lokals Rendering vereint. Extruded bliibt i de Farb-TTF und de Webschrifte.

### Release 1.0.4

Jedes Zeiche isch a allne zwölf Masters prüeft worde, i beidne Familie und mit Extrusion.

- Stämm, Böge, Balke und Diagonale folged eim Strichmodell. E Verbindig, wo bi Regular suuber isch, bliibt bi jedem Gwicht und jeder Breiti suuber. D `6`, `7`, `9`, `4`, `5` und di chliine Böge mached kei Stufe und kei Buuch meh.
- Rundi Buechstabe bhalted bi jedem Gwicht iri Höchi. Schwäri Schnitt wachsed i de Innenruum und nöd über d Versal- und x-Höchi use.
- D Extrusionswänd folged jeder Verbindig, wänn si sich verschiebt. A keim Master fählt e Wand oder hebt sich mit de Nachbarwand uf.
- Akzänt uf Chliibuechstabe händ Abstand zum Buechstabe, Pünkt haltet mit em Stamm mit, und de Schwanz vom `@` schlüsst a d Spirale aa.

### Quellcode und Lizenz

De Generator, d Tests, d Schriftquelle und d Release-Dateie sind uf [github.com/xadcv/loetschberg](https://github.com/xadcv/loetschberg). S interaktive Schriftmuster isch uf [xadcv.github.io/loetschberg](https://xadcv.github.io/loetschberg/?lang=gsw-CH).

Lötschberg isch under de [SIL Open Font License 1.1](LICENSE) veröffentlicht. Copyright © 2026 ADCV.

- Du derfsch d Schrifte privat und kommerziell bruuche, i Dokumänt, Apps und Websiite iibette und mit Software zäme wiitergäh.
- Du derfsch d Schrifte verändere und s Resultat wiiterverteile.
- Jedi Kopie mues de Copyright-Hiiwiis und d Lizenz debii ha.
- Veränderti Versione müend under de gliiche Lizenz bliibe. D Schrifte elei derf me nöd verchaufe.
- Es isch kei Reserved Font Name iitreit. E veränderti Version derf drum de Name Lötschberg bhalte.
- D Lizenz gilt au für de Generator, d Build-Skript und d UFO-Quelle im Repository. D OFL zellt die zur Font Software.
- Dokumänt und Grafike, wo mit de Schrifte gmacht sind, sind a d Lizenz nöd bunde.
