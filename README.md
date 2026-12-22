# Makrorechner

Kalorien, Eiweiß, Fett und Kohlenhydrate für Abnehmen, Halten und Aufbauen –
als einzelnes HTML-Dokument, ohne Server, ohne Tracking, ohne externe
Abhängigkeiten.

**Live:** https://www.btm404.de/Makrorechner/

---

## Was die Anwendung kann

| Bereich | Funktion |
|---------|----------|
| **Bedarf** | Grundumsatz, Tagesbedarf, BMI, Zielkalorien |
| **Nährstoffe** | Eiweiß, Fett, Kohlenhydrate in Gramm; Orientierung zu Ballaststoffen, Zucker, Salz, Trinken |
| **Verlauf** | voraussichtliches Gewicht über 26 Wochen mit sinkendem bzw. steigendem Verbrauch, Zeit bis zum Zielgewicht |
| **Nachjustieren** | echter Verbrauch aus Essprotokoll und Gewichtsänderung |
| **Auf dem Teller** | Beispieltage mit Mengen: alles, vegetarisch, vegan; 3 bis 5 Mahlzeiten |
| **Ein Topf, mehrere Teller** | bis zu vier Personen teilen ein Gericht passend zu ihren Zielen |
| **Küchenblatt** | eine Seite A4 zum Aufhängen, für eine Person oder den Haushalt |

---

## Bedienung

Angaben eintragen, das Ergebnis erscheint sofort. „+ Person“ legt weitere
Personen an. „Küchenblatt drucken“ und „Drucken / als PDF“ öffnen den
Druckdialog; BMI, Alter und Gewicht stehen nicht auf dem Blatt.

„Nur Ziele teilen“ erzeugt einen Link mit Namen, Kalorien und Nährstoffen,
„Alles teilen“ einen Link mit allen Eingaben, also auch Alter, Größe und
Gewicht. Die Angaben stehen hinter „#“; dieser Teil wird nicht an einen Server
übertragen.

Sämtliche Berechnungen laufen ausschließlich im Browser; Eingaben werden weder
gespeichert noch übertragen.

---

## Annahmen & Grenzen

Unverbindliche Modellrechnung für gesunde Erwachsene ab 18 Jahren. Ersetzt
keine ärztliche Beratung und keine Ernährungsberatung. Nicht für
Schwangerschaft und Stillzeit.

- Grundumsatz nach Mifflin-St Jeor: 10 × kg + 6,25 × cm − 5 × Jahre + 5
  (Männer) bzw. − 161 (Frauen). Abweichungen von 10 % und mehr sind möglich.
- Tagesbedarf = Grundumsatz × Aktivität (1,4 bis 2,0; Sport + 0,15 oder + 0,3).
- Ziel: −10/−15/−20 % oder +5/+10 %, nie unter dem Grundumsatz; unter BMI 18,5
  kein Abnehmen.
- Eiweiß je kg: 0,8 g, ab 65 Jahren 1,0 g, mit Krafttraining 1,6 g, beim
  Abnehmen 1,2 bzw. 2,0 g; mindestens 15 %, höchstens 35 % der Kalorien;
  höchstens mit dem Gewicht bei BMI 30 gerechnet.
- Fett 30 % der Kalorien, Rest Kohlenhydrate; „Weniger Kohlenhydrate“ 25 %.
- 1 kg Körpergewicht = 7.700 kcal (Faustregel).
- Eigene Setzungen: Prozentstufen, Sportstufe + 0,15, Eiweiß beim Abnehmen,
  Unter- und Obergrenze beim Eiweiß.

Quellen (Stand Dezember 2026): Deutsche Gesellschaft für Ernährung,
Referenzwerte (Eiweiß, Aktivität, Ballaststoffe) und Empfehlungen (Trinken,
Salz, Zucker); Frankenfield u. a. 2005 (Vergleich der Formeln); Morton u. a.
2018 (Eiweiß und Krafttraining).

---

## Datenquellen

Nährwerte: Max Rubner-Institut (2025): Bundeslebensmittelschlüssel (BLS),
Version 4.0 – Deutsche Nährstoffdatenbank. Karlsruhe.
DOI: [10.25826/Data20251217-134202-0](https://doi.org/10.25826/Data20251217-134202-0).
Lizenz: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.de).
Änderungen: Auswahl, gekürzte Namen, gerundete Werte. Die Werte sind fest
eingebaut; es wird nichts abgerufen.

---

## Technik

- Eine einzige HTML-Datei, reines HTML/CSS/JavaScript, keine Frameworks.
- Diagramme als Inline-SVG; vollständig offline lauffähig.
- Keine Cookies, keine Speicherung auf dem Gerät, kein Tracking.
- Strenge Content Security Policy: Die Seite darf nichts von außen nachladen.
- Hell- und Dunkelmodus (folgt der Geräteeinstellung, im Zahnrad umschaltbar).
- `index.html` ist minifiziert.

---

## Schriften

Saira Stencil One – © 2019 The Saira Stencil Project Authors, Barlow
Condensed – © 2017 The Barlow Project Authors, beide SIL Open Font License 1.1.
Siehe [OFL.txt](OFL.txt).

---

© 2026 tangomike. Alle Rechte vorbehalten – auch an Logo, Favicon, Grafiken, Texten und Gestaltung sowie an den Zeichen „btm404“ und „tangomike“; jede Verwendung, auch auszugsweise oder zum Training von Software, nur mit schriftlicher Genehmigung. Ausgenommen sind Schriften und Nährwerte Dritter. Siehe [LICENSE](LICENSE).
Kontakt, Lob und Tadel: operator@btm404.de
[Übersicht & Datenschutz](https://www.btm404.de/)
