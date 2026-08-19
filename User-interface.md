### Compact view
<img width="900" height="381" alt="LogRunner_View_Compact_900" src="https://github.com/user-attachments/assets/23d0c1c7-c833-496b-beaa-c6656089c1e9" />

### Detail view
<img width="900" height="845" alt="LogRunner_View_Detailt_900" src="https://github.com/user-attachments/assets/c664ffc8-f4a3-475e-90d7-9ac41b70ce8c" />

### Worked bands
<img width="900" height="543" alt="LogRunner_WorkedBands_900" src="https://github.com/user-attachments/assets/c901282e-e9c5-4514-8bf6-47468a8e6403" />

### Map
<img width="900" height="854" alt="LogRunner_Map_Map_900" src="https://github.com/user-attachments/assets/5e61d93d-5288-4135-948d-88422c203056" />

### Globe
<img width="900" height="854" alt="LogRunner_Map_Globe_900" src="https://github.com/user-attachments/assets/d29f7fb4-d76f-41ea-9984-0b98c56f1986" />

### Azimuth
<img width="900" height="854" alt="LogRunner_Map_Azimuth_900" src="https://github.com/user-attachments/assets/51b0e7da-2946-4306-a4e7-5a60731d1c78" />

### Path
<img width="900" height="854" alt="LogRunner_Map_Map_Path_900" src="https://github.com/user-attachments/assets/fe4b677f-f7cf-4eb2-af50-534774533637" />

### Locator grid
<img width="900" height="854" alt="LogRunner_Map_Globe_Path_Grid_900" src="https://github.com/user-attachments/assets/be729621-ece8-4d60-94e6-a8cbe74d1fdf" />

### CQ Zones
<img width="900" height="854" alt="LogRunner_Map_Globe_Path_CQZone_900" src="https://github.com/user-attachments/assets/02a6b310-1759-4cb0-93fd-8a7e49784979" />

### ITU Zones
<img width="900" height="854" alt="LogRunner_Map_Globe_Path_ITUZone_900" src="https://github.com/user-attachments/assets/34f5a0a2-3677-4aeb-b0ad-7799923827bc" />

### Prefix
<img width="900" height="854" alt="LogRunner_Map_Globe_Path_Prefix_900" src="https://github.com/user-attachments/assets/4f03c8b7-f8eb-49bc-ae85-435355c4aa6f" />

### Propagation

# Der Reiter *Ausbreitung*

Der einzige Bereich in LogRunner, der nichts anfasst. Er füllt kein Feld, ändert kein QSO und
stellt keine Frequenz. Er beantwortet die Frage, die **vor** dem Griff zum Abstimmknopf steht:
Geht überhaupt etwas – und wenn ja, wo?

Die Zahlen stammen von **hamqsl.com** (N0NBH). LogRunner holt sie höchstens stündlich ab und
legt die Antwort lokal ab. Ohne Verbindung steht der letzte Abruf mit seinem Zeitstempel da;
nach drei Stunden ohne frische Werte markiert das Panel sie als *veraltet*.

---

## 1. Die acht Karten

| Karte | Bedeutung |
| --- | --- |
| **SFI** | Solarer Fluss auf 10,7 cm in SFU – das Maß, an dem alles andere hängt |
| **SN** | Sonnenfleckenzahl |
| **A** | A-Index, Tagesmittel der erdmagnetischen Störung |
| **K** | K-Index, die letzten drei Stunden |
| **MUF** | Höchste nutzbare Frequenz in MHz |
| **X-Ray** | Röntgenfluss der Sonne in Klassenschreibweise (`C1.8`) |
| **Geomag** | Zustand des Erdmagnetfelds (`QUIET`, `UNSETTLED`, `ACTIVE`, …) |
| **S/N** | Störpegel in S-Stufen (`S1-S2`) |

Die Kürzel bleiben in jeder Sprache dieselben – ein zu „SFZ" verdeutschter Solarfluss wäre
eine Angabe, die niemand wiedererkennt. Der ausgeschriebene Name steht im Tooltip.

---

## 2. Der Trend je Wert

Die Karten sagen, **wie** die Bedingungen sind. Die Frage, nach der man tatsächlich handelt,
ist aber eine andere: **werden sie besser oder schlechter?**

Ein K-Index von 3, der von 5 herunterkommt, heißt: die Störung klingt ab, die Bänder kommen
zurück. Ein K-Index von 3, der von 1 heraufkommt, heißt: eine Störung zieht auf. Dieselbe
Zahl, entgegengesetzte Entscheidung. Aus einer einzelnen Messung ist das nicht zu lesen.

Vier der acht Werte lassen sich fortschreiben. Sie tragen deshalb je **einen Pfeil, eine
Differenz und eine kleine Kurve**:

```
SFI  152  ▲ +6   ╱‾      SN   87  ▲ +4   ╱‾
A      7  ▼ −2   ‾╲      K     2  ▼ −2   ‾╲
```

### Grün heißt besser – immer

Beim Solarfluss und der Sonnenfleckenzahl ist das der **steigende** Pfeil, beim A- und
K-Index der **fallende**. Ein grüner Pfeil zeigt also in der einen Zeile nach oben und in der
nächsten nach unten. Das ist kein Fehler, sondern der Kern der Darstellung:

* Die **Form** des Pfeils sagt, was die Zahl getan hat.
* Die **Farbe** sagt, was das bedeutet.

Auch die Worte richten sich nach der Farbe, nicht nach dem Pfeil: ein fallender K-Index liest
sich als *verbessert sich*.

### Wann überhaupt ein Pfeil erscheint

Jeder Wert hat eine eigene Schwelle. Darunter gilt er als stabil.

| Wert | Bewegung, ab der ein Pfeil erscheint | steigend bedeutet | fallend bedeutet |
| --- | --- | --- | --- |
| **SFI** | mehr als 3 SFU | besser | schlechter |
| **SN** | mehr als 3 | besser | schlechter |
| **A** | mehr als 2 | **schlechter** | **besser** |
| **K** | jede Bewegung | **schlechter** | **besser** |

Der K-Index bekommt keinen Spielraum: neun ganzzahlige Stufen, jede davon ein anderes
Bandbild. Beim Solarfluss dagegen wandern zwei, drei Punkte zwischen zwei Abrufen, ohne etwas
zu heißen.

### Ein Trend muss zweimal gesehen werden

Der Feed springt zwischen zwei Messungen gern um einen Punkt hin und her. Ein Pfeil, der bei
jedem dieser Sprünge umkippt, wäre Rauschen im Gewand einer Information.

Eine Richtung wird deshalb erst angezeigt, wenn die **vorherige Messung dieselbe Richtung**
ergeben hat. Sonst steht dort *stabil*. Der Preis: eine echte Wende erscheint eine Messung zu
spät. Bei einer stündlichen Zahl ist das die richtige Seite, auf der man falsch liegt.

Ausnahme: Solange es noch keine vorletzte Messung gibt, wird die einzelne vorhandene
Differenz gezeigt – ein zwei Messungen tiefer Verlauf stünde sonst dauerhaft auf *stabil*.

---

## 3. Der Gesamttrend (*Overall trend*)

Unter den Karten steht **eine Zeile für den, der sonst nichts liest**. Sie besteht aus drei
Teilen, die drei verschiedene Fragen beantworten:

```
Gesamttrend:  [▲ verbessert sich +7]   ▓▓▓▓▓▓▓░░░░░ 54   ╱‾   Zeitraum [3h] 6h 12h 24h
                   Richtung              Niveau      Verlauf
```

**1. Der farbige Chip – wohin es geht.** Pfeil, Wort und Differenz, nach denselben Regeln wie
die Einzelwerte: grün heißt besser. Die Schwelle ist hier **5 Punkte** – ein gewichteter
Mittelwert aus vier Zahlen bewegt sich weniger als jede einzelne von ihnen, deshalb bekommt er
eine eigene, größere Schwelle. Auch die Bestätigung über zwei Messungen gilt hier.

**2. Der Balken mit der Zahl – wie gut es gerade ist.** Ein Wert zwischen 0 und 100. Er bleibt
bewusst in der Akzentfarbe und borgt sich das Grün des Trends **nicht** aus: „wie gut" und
„wohin" sind zwei verschiedene Aussagen, und in einer Farbe gezeichnet wäre keine von beiden
mehr lesbar.

**3. Die kleine Kurve – welche Form der Verlauf zuletzt hatte.**

### Wie die Zahl entsteht

Jeder der vier Werte wird zuerst auf eine Skala von 0 bis 1 gebracht, wobei 0 immer das
schlechtere Ende ist. Die Bereiche sind nicht die theoretischen Extreme, sondern die Spanne
zwischen „so schlecht wie es wird" und „so gut wie es wird":

| Wert | Bereich | Richtung | Gewicht |
| --- | --- | --- | --- |
| **SFI** | 60 – 220 SFU | höher ist besser | **35 %** |
| **SN** | 0 – 200 | höher ist besser | **15 %** |
| **A** | 0 – 10 | niedriger ist besser | **25 %** |
| **K** | 0 – 9 | niedriger ist besser | **25 %** |

Werte außerhalb werden gekappt: ein Solarfluss von 300 ist nicht dreimal so gut wie einer von
220, er ist schlicht das obere Ende der Skala.

Der Solarfluss wiegt am schwersten, weil er entscheidet, welche Bänder überhaupt existieren.
Die Sonnenfleckenzahl wiegt am leichtesten, weil sie weitgehend dieselbe Aussage ein zweites
Mal macht. Die beiden erdmagnetischen Werte wiegen zusammen so viel wie der Solarfluss: sie
können kein Band öffnen, aber jeder von beiden kann alle schließen.

**Rechenbeispiel** – SFI 152, SN 87, A 7, K 2:

| Wert | normiert | × Gewicht |
| --- | --- | --- |
| SFI 152 | (152 − 60) / 160 = 0,575 | 0,201 |
| SN 87 | 87 / 200 = 0,435 | 0,065 |
| A 7 | 1 − 7/10 = 0,300 | 0,075 |
| K 2 | 1 − 2/9 = 0,778 | 0,194 |
| | **Summe** | **0,536 → Score 53,6** |

Fehlt ein Wert im Abruf, fällt er heraus und die übrigen Gewichte tragen den Rest – ein
Dokument ohne Sonnenfleckenzahl bekommt also den Wert der anderen drei (im Beispiel: 55,4)
und nicht eine schlechte Note für eine Zahl, die gar nicht da war.

### Was die Zahl ist – und was nicht

Sie ist **zum Vergleich mit sich selbst** gedacht und mit sonst nichts. Vier Messwerte ergeben
zusammen keine Messung von irgendetwas; es gibt keine Skala in der Ausbreitungslehre, auf der
„54" etwas bedeutete. Was der Wert kann, ist die Frage beantworten: *steht es jetzt besser da
als vor drei Stunden?* Genau dafür existiert er.

Er ist entsprechend **nicht** vergleichbar mit Angaben anderer Programme, nicht mit dem
Vortag in absoluten Zahlen zu verrechnen und keine Vorhersage.

---

## 4. Der Zeitraum

Rechts in derselben Zeile: **3 / 6 / 12 / 24 Stunden**, voreingestellt drei. Diese Auswahl
entscheidet **beides**:

* wogegen jede Differenz gerechnet wird – jeder Pfeil, jede Zahl hinter dem Pfeil und der
  Gesamttrend;
* wie weit die kleinen Kurven zurückreichen.

Verglichen wird gegen die **neueste Messung, die mindestens so alt ist wie das Fenster**.
Fehlt in genau dieser Messung ein Wert, wird eine ältere genommen – aber höchstens noch einmal
die Fensterbreite weit. Danach steht lieber gar kein Vergleich als einer über einen ganz
anderen Zeitraum als den, der auf der Schaltfläche steht.

Drei Stunden entsprechen ungefähr drei Messungen und sind die kürzeste Spanne, über die der
Feed sich überhaupt bewegt hat. Ein Tag ist so weit zurück, wie ein Trend noch etwas über
heute sagt.

---

## 5. Die kleinen Kurven

Linien und sonst nichts: keine Achsen, keine Skala, kein Gitter. Gefragt ist nicht „wie hoch
ist der Solarfluss" – die Zahl steht daneben –, sondern „welche Form hatte er zuletzt". In
einer Kurve von kaum zwanzig Pixeln Höhe macht jede zusätzliche Markierung das schwerer statt
leichter.

Jede Kurve skaliert auf **ihre eigenen** Extremwerte. Ein Anstieg des A-Index ist damit auch
an einem ruhigen Tag sichtbar; die Höhe sagt dafür nichts Absolutes, und genau darum steht die
Zahl daneben. Der Zeitstempel eines Punktes steht im Tooltip.

Gezeichnet werden nur Messungen **innerhalb** des gewählten Fensters – die älteren werden
zwar vorgehalten, aber nur, damit die Differenzen etwas zum Vergleichen haben. Bei mehr als 32
Punkten wird gleichmäßig ausgedünnt, nie am alten Ende abgeschnitten: eine Linie aus dem
halben Fenster zeigte eine Form, die das Fenster nicht hatte.

---

## 6. Die Bandtabelle und die Spalte *Tendenz*

Unter dem Gesamttrend steht die Tabelle, um die es eigentlich geht: **vier Bandgruppen × Tag
und Nacht**, jede Zelle grün, gelb oder rot. Das sind N0NBHs Einschätzungen, unverändert
übernommen.

Darunter, kleiner, was der Feed über UKW sagt – Aurora und sporadisches E, je Region. An den
meisten Tagen steht dort überall *Band zu*; der eine Tag, an dem es nicht so ist, soll ohne
Nachfragen auf dem Schirm stehen.

Die vierte Spalte **Tendenz** stammt dagegen aus dem eigenen Verlauf. Welche Zahl eine
Bandgruppe beherrscht, ist keine Erfindung des Programms, sondern steht in jeder
Ausbreitungsfibel: die hohen Bänder brauchen Ionisation und leben vom Solarfluss, die tiefen
haben davon genug und werden von erdmagnetischer Störung ruiniert.

| Bandgruppe | maßgeblich | zweite Stimme |
| --- | --- | --- |
| 80 m – 40 m | K-Index | A-Index |
| 30 m – 20 m | K-Index | SFI |
| 17 m – 15 m | SFI | K-Index |
| 12 m – 10 m | SFI | K-Index |

Sagt die maßgebliche Zahl nichts, spricht die zweite.

**Das ist keine Vorhersage und wird auch nicht als eine angeboten.** Die Spalte sagt: *der
Wert, an dem diese Bandgruppe hängt, bessert sich* – was etwas völlig anderes und sehr viel
Kleineres ist als die Behauptung, das Band werde offen sein.

---

## 7. Woher der Verlauf kommt

Den Verlauf dieser Zahlen veröffentlicht niemand in abrufbarer Form – also führt LogRunner ihn
selbst. Jede **erfolgreich** geholte Messung wandert in eine eigene kleine Datenbank
(`data/propagation.sqlite`), **30 Tage rollierend**. Dreißig, weil sich die Sonne in
siebenundzwanzig Tagen einmal dreht: die Wiederkehr eines koronalen Lochs ist das längste
Muster, das aus diesen vier Zahlen überhaupt zu lesen ist.

Der Schlüssel ist der **Zeitstempel des Feeds selbst**, nicht der Moment des Abrufs. Der Feed
wird stündlich neu gebaut; zwei Abrufe innerhalb derselben Stunde sind damit dieselbe Messung
und überschreiben sich.

Praktische Folgen:

* Der Trend wird **nie** über das Netz gelesen. Er kommt von der Platte und steht deshalb auch
  ohne Verbindung da.
* Ein gelöschter Zwischenspeicher (`solar.json`) kostet die **Karten**, nicht die Kurven.
* Ein gelöschter Verlauf kostet die **Kurven**, nicht die Karten.
* Die Datei darf jederzeit gelöscht werden; verloren ist dann ein Monat kleiner Kurven.
* Am Fuß des Panels steht, wie viele Messungen gespeichert sind, im Tooltip der Pfad.

Solange zu wenige Messungen vorliegen, sagt das Panel das **in Worten**. Vier Karten ohne
Pfeil sähen sonst nach einer kaputten Anzeige aus statt nach einer wartenden.

<img width="900" height="658" alt="LogRunner_Propagation_900" src="https://github.com/user-attachments/assets/637eb4bb-b96d-4af5-9365-4a38721a4d69" />

### DX Cluster bandmap

The band map display shows the individual DX cluster reports on the respective band, categorised by mode. The display can be filtered using the band filter above. **Clicking** on an entry transfers the data to the QSO entry form and, if CAT control is active, sends the information to the connected transceiver. **Double-clicking** opens the qrz.com page for the station in question. The ‘**Drop after**’ option allows you to specify after how many minutes an individual entry is removed from the band map.

<img width="900" height="1054" alt="LogRunner_DX_cluster_bandmap_900" src="https://github.com/user-attachments/assets/f8141346-89f3-4ae7-84dc-a26f0c610629" />

### DX Cluster alarm
<img width="900" height="854" alt="LogRunner_DX_cluster_Alarm_900" src="https://github.com/user-attachments/assets/b060d490-0a05-450e-b747-625f143c4d83" />

### DX Cluster statistics
<img width="900" height="861" alt="LogRunner_DX_cluster_Statistics_900" src="https://github.com/user-attachments/assets/fb0b5cea-0bdd-4d31-9cb5-373c65e1dc9f" />
