<p align="center">
  <img src="icons/glas-dunkel.png" width="96" alt="App-Icon: Glas mit Münzen und Geldscheinen">
</p>

<h1 align="center">Finanzmanager</h1>

<p align="center">
  Einnahmen, Ausgaben und Erspartes im Blick, als Web-App für das iPhone.<br>
  <a href="https://bodi-marian.github.io/finanzmanager/anleitung/"><strong>Video ansehen und App installieren</strong></a>
</p>

<p align="center">
  <img src="docs/app/uebersicht.jpg" width="31%" alt="Übersicht der App mit Beispieldaten">
  <img src="docs/app/vertraege.jpg" width="31%" alt="Verträge der App mit Beispieldaten">
  <img src="docs/app/umsaetze.jpg" width="31%" alt="Umsätze der App mit Beispieldaten">
</p>

Alle Zahlen in den Bildern sind Beispieldaten.

## Funktionen

Unten in der App gibt es fünf Reiter: Übersicht, Verträge, Eintragen, Umsätze und Sparkonten.

- **Übersicht** für Monat und Jahr: was noch verfügbar ist, was ausgegeben und gespart wurde, dazu ein Tortendiagramm nach Kategorien
- **Monatsbudget**, das sich aus den eingetragenen Einnahmen berechnet
- **Kategorien** zum Antippen: Unter Einkauf gehört der ganze Kassenzettel aus Supermarkt oder Drogerie, unter Shopping Kleidung, Elektronik und Möbel. Unterkategorien gibt es zum Beispiel für Leasing, Kfz-Versicherung und Tanken / Laden unter Mobilität, dazu eigene Kategorien mit Namen und Symbol
- **Wiederholungen** für Gehalt, Miete, Abos oder Sparbeträge: wöchentlich, monatlich, vierteljährlich oder jährlich
- **Verträge**, zum Beispiel Versicherungen, Strom oder Handy: einmal eintragen, jede Abbuchung steht im fälligen Monat von selbst bei den Ausgaben und ist in den Umsätzen schon vorher als geplant zu sehen. Dazu die Kosten pro Monat und Jahr und ein Hinweis in der App, bevor eine Kündigungsfrist endet
- **Umsätze** nach Monat, gegliedert in Einnahmen, Gespartes und Ausgaben, mit **Monatsvergleich** insgesamt und je Kategorie. Der laufende Monat wird mit denselben Tagen des Vormonats verglichen
- **Sparkonten** mit Zinsen und ein **Schließfach** für Wertgegenstände, bei Gold mit aktuellem Materialwert und Gewinn oder Verlust. Bekannte Goldmünzen wie Krügerrand und Maple Leaf sowie Barren lassen sich nach Größe und Anzahl auswählen
- **Goldpreis** in Euro pro Gramm und Feinunze, in der Jahresansicht als Diagramm
- **Face-ID-Sperre** per Passkey, freiwillig
- **Backup** als Datei exportieren und importieren
- **Designs** in Hell, Dunkel und Rosa, dazu vier App-Icons

<p align="center">
  <img src="docs/app/eintragen.jpg" width="31%" alt="Eintragen der App mit Beispieldaten">
  <img src="docs/app/sparkonten.jpg" width="31%" alt="Sparkonten der App mit Beispieldaten">
  <img src="docs/app/jahr.jpg" width="31%" alt="Jahresansicht der App mit Beispieldaten">
</p>

## Auf dem iPhone installieren

<p align="center">
  <a href="https://bodi-marian.github.io/finanzmanager/anleitung/"><img src="docs/installation.jpg" width="240" alt="Installationsvideo abspielen"></a><br>
  <a href="https://bodi-marian.github.io/finanzmanager/anleitung/"><strong>Zuerst das Video ansehen</strong></a> (100 Sekunden, ohne Ton), darunter geht es zur App
</p>

Oder Schritt für Schritt:

1. Öffne <https://bodi-marian.github.io/finanzmanager/> in **Safari**.
2. Tippe auf das Paletten-Symbol und wähle Design und App-Icon.
3. Tippe auf **Teilen** und dann auf **Zum Home-Bildschirm**.
4. Öffne die App vom Home-Bildschirm und trage erst dort deine Daten ein. Safari und die installierte App speichern getrennt.

Updates lädt die App beim Öffnen. Siehst du eine Neuerung noch nicht, schließe die App ganz und öffne sie neu.

## Deine Daten

- Alle Einträge liegen nur im Speicher der App auf deinem Gerät. Es gibt kein Konto und keinen Server für deine Daten.
- **Löschst du die App vom Home-Bildschirm, sind auch die Daten weg.** Exportiere deshalb regelmäßig ein Backup über die Einstellungen.
- Daten und Backup-Dateien sind nicht verschlüsselt. Die Face-ID-Sperre verdeckt nur die Anzeige. Trage keine PINs oder Passwörter ein.
- Für den Goldpreis fragt die App [gold-api.com](https://gold-api.com) ab, ersatzweise [CoinGecko](https://www.coingecko.com). Den Jahresverlauf lädt sie von [frankfurter.dev](https://frankfurter.dev). Finanzdaten werden dabei nicht übertragen.
- In der App läuft kein Besucherzähler. Nur die [Anleitungsseite](https://bodi-marian.github.io/finanzmanager/anleitung/) zählt Besuche und Klicks auf den Knopf zur App, mit [GoatCounter](https://www.goatcounter.com/help/privacy) und ohne Cookies.
- Die App rechnet Zinsen vor Steuern. Der Goldwert ist der reine Materialwert und kein Ankaufspreis.

## Feedback

Vorschläge und Fehler kannst du über das Sprechblasen-Symbol oben in der App senden. Es öffnet ein Google-Formular.

## Technik

Die App ist eine einzelne HTML-Datei mit eingebettetem CSS und JavaScript, ohne Frameworks und ohne Build-Schritt. Veröffentlicht wird sie über GitHub Pages.

| Pfad | Inhalt |
| --- | --- |
| `index.html` | die komplette App |
| `anleitung/` | Seite mit Installationsvideo und Knopf zur App |
| `icons/` | die vier App-Icons |
| `docs/` | Bilder und Installationsvideo für diese README |

Zum Ausprobieren auf dem eigenen Rechner:

```sh
git clone https://github.com/bodi-marian/finanzmanager.git
cd finanzmanager
python3 -m http.server 8000
```

Danach <http://localhost:8000> im Browser öffnen.

Ein Teil der Symbole stammt von [Lucide](https://lucide.dev) (ISC-Lizenz).
