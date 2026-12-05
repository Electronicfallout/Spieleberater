# Hive Games Spieleberater

Beratungstool für Mitarbeiter: lagernde Brettspiele nach Spielerzahl, kooperativ, solo, Sprache und mehr filtern.

**Live-Link:** https://electronicfallout.github.io/Spieleberater/

Am Handy: Link öffnen, dann „Zum Home-Bildschirm“ (iPhone: Teilen-Menü, Android: Drei-Punkte-Menü). Danach startet das Tool wie eine App.

Die Seite wird aus der Claude-Version des Spieleberaters gebaut (`index.html` nicht von Hand ändern, sondern neu bauen).

## Eigenen Bestand importieren (CSV/Excel)

Oben auf der Seite: **„Eigenen Bestand importieren (CSV/Excel)“**. Damit kann jeder Laden seinen Lagerbestand aus der eigenen Warenwirtschaft laden, statt den Hive-Games-Bestand zu nutzen.

- Dateien: CSV (Trennzeichen `;` `,` Tab oder `|`, UTF-8 oder Windows-Zeichensatz) oder Excel `.xlsx`. Alte `.xls`-Dateien bitte als `.xlsx` oder CSV speichern.
- Nötig ist nur eine Spalte mit dem Artikelnamen. Optional: EAN/GTIN, Bestand (lagernd = größer als 0 oder „ja“; ohne Spalte gilt alles als lagernd), Preis, Kategorie/Warengruppe (zum Abwählen von Zubehör). Die Spalten werden automatisch erkannt und lassen sich ändern.
- Abgleich mit den vorhandenen Spielprofilen per Name (auch mit kleinen Abweichungen). Unsichere Treffer und Artikel ohne Profil werden vor dem Übernehmen gezeigt und können einem Profil zugeordnet werden. Diese Zuordnungen werden gemerkt (per EAN und Name) und beim nächsten Import automatisch genutzt.
- Artikel ohne Profil erscheinen unten unter „Weitere lagernde Spiele ohne Profil“.
- Die Datei wird nur im Browser gelesen und auf dem Gerät gespeichert (nichts wird hochgeladen). Jedes Gerät importiert selbst. „Hive-Games-Bestand verwenden“ schaltet zurück.
- Zum Ausprobieren: [`beispiel-bestand.csv`](beispiel-bestand.csv) bzw. [`beispiel-bestand.xlsx`](beispiel-bestand.xlsx).
