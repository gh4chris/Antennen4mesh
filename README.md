# Antennen für Meshtastic

![Titelbild: Funkmast](bilder/titel.jpg)

## Eine kurze Einführung in Antennen

Damit die Hochfrequenzenergie (HF) deines Knotens effizient in die Umgebung abgestrahlt wird, brauchst du eine abgestimmte, also an die Betriebsfrequenz angepasste Antenne. Eine Antenne muss so konstruiert sein, dass sie bei einer bestimmten Frequenz Energie möglichst effizient überträgt. Bei Meshtastic liegt diese Frequenz im hier betrachteten europäischen UHF-Band bei **868,5 MHz**. Deshalb können unsere Antennen, anders als viele Amateurfunkantennen für niedrigere Frequenzen, relativ kurz sein: je nach Bauart etwa **5 bis 100 cm**.

Die Abmessungen einer Antenne hängen normalerweise von der Frequenz des Signals ab, das sie senden oder empfangen soll.

Stell dir eine Stimmgabel vor: Damit ihre Schwingungen ein Weinglas zum Zerbrechen bringen können, muss das Glas bei dieser Frequenz besonders gut mitschwingen, also in Resonanz sein. Ähnlich funktioniert eine Antenne. Ihre Länge muss auf einen Bruchteil der Wellenlänge des gewünschten HF-Signals abgestimmt sein. Je höher die Frequenz, desto kürzer die Wellenlänge und desto kleiner kann die Antenne sein.

**Wellenlänge:**

$$\lambda = \frac{c}{f}$$

Dabei ist **c** die Lichtgeschwindigkeit, **λ** die HF-Wellenlänge und **f** die Frequenz.

Antennen werden häufig für einen bestimmten Bruchteil der Wellenlänge ausgelegt, zum Beispiel **½, ¼ oder 1/16**.

## Wie lässt sich die Qualität einer Antenne messen?

Eine übliche Kenngröße für die Anpassung einer Antenne ist das **Stehwellenverhältnis (SWR)**. Es beschreibt, wie gut die Antenne an die Speiseleitung angepasst ist und welcher Anteil der zugeführten HF-Leistung wegen Fehlanpassung zurück zum Funkgerät reflektiert wird.

Wie der Name sagt, handelt es sich um ein Zahlenverhältnis. Eine perfekt angepasste Antenne hätte ein **SWR von 1,00:1**. Eine schlechter angepasste Antenne könnte beispielsweise **1,8:1** oder mehr erreichen. Je näher die erste Zahl an 1 liegt, desto besser ist die Anpassung bei der gewünschten Frequenz.

Zur SWR-Messung im UHF-Bereich verwenden wir einen **Vektornetzwerkanalysator (VNA)**. Wir schließen die Antenne oder die Kombination aus Kabel und Antenne an und messen das SWR bei der interessierenden Frequenz. Einen einfachen VNA gibt es für ungefähr **80 £**.

Das SWR gibt Aufschluss über Verluste durch Fehlanpassung. Bei Meshtastic senden wir nur mit geringer HF-Leistung. Deshalb wollen wir möglichst wenig davon verschwenden. Beim Empfang soll die Antenne möglichst viel von der eintreffenden HF-Energie aufnehmen. Daher ist eine gut abgestimmte Antenne wichtig.

Eine weitere wichtige Kenngröße ist der **Antennengewinn**, der von Bauform und Konstruktion abhängt. Eine einfache Monopolantenne kann beispielsweise einen Gewinn von **+2 dBi** haben, während eine große kollineare Antenne **+12 dBi** oder mehr erreichen kann. Der Gewinn wird in Dezibel (dB) angegeben.

## Warum wird alles in Dezibel gemessen?

Es geht darum, sehr große Wertebereiche übersichtlich darzustellen. Die Dezibelskala ist nicht linear, sondern **logarithmisch**. Dadurch lassen sich sehr kleine und sehr große Werte bequem ausdrücken.

Für Meshtastic sind vor allem zwei Einheiten interessant:

| Einheit | Bedeutung |
|---|---|
| **dBi** | Relativer Antennengewinn gegenüber einem theoretischen isotropen Strahler, der in alle Richtungen gleichmäßig abstrahlt. Das „i“ steht für „isotrop“. |
| **dBm** | Absolute HF-Leistung auf einer logarithmischen Skala. **0 dBm = 1 mW**. |

Eine Verdoppelung der Leistung entspricht auf der dB-Skala ungefähr **+3 dB**, eine Halbierung ungefähr **−3 dB**. Eine Antenne mit +6 dBi bündelt die Strahlung in ihrer Hauptstrahlrichtung beispielsweise doppelt so stark wie eine mit +3 dBi.

Ein Meshtastic-Knoten sendet beispielsweise mit etwa **+22 dBm**, das entspricht **158 mW** HF-Leistung. Für die Umrechnung gibt es Tabellen und Online-Rechner.

![Umrechnungstabelle dBm zu mW](bilder/dbm-tabelle.png)

Der **RSSI-Wert** (Received Signal Strength Indicator, Empfangssignalstärke) eines benachbarten Knotens kann beispielsweise **−104 dBm** betragen. Die Tabelle zeigt, wie winzig diese empfangene HF-Leistung tatsächlich ist!

## Welche Antennentypen gibt es?

Die Antennentheorie ist komplex genug, um ganze Bücher zu füllen. Für Meshtastic können wir uns auf einige grundlegende und besonders nützliche Bauformen konzentrieren.

### Monopolantenne

![Monopolantenne mit Radials](bilder/monopol.jpg)

Eine einfache Antenne mit einem einzelnen vertikalen Strahler. Darunter befinden sich manchmal mehrere waagerechte oder schräg nach unten verlaufende Elemente als **Gegengewicht (Groundplane)**, besonders bei erhöht montierten Antennen. Der Strahler ist bei der gewünschten Frequenz meist ungefähr **¼ Wellenlänge** lang.

Monopolantennen strahlen rund um die vertikale Achse ab, also **omnidirektional**. Die Abstrahlung ist jedoch nicht in alle Raumrichtungen gleich stark.

### Dipolantenne

![Vertikale Dipolantenne](bilder/dipol.jpg)

Ein Dipol besteht aus zwei gespeisten beziehungsweise strahlenden Abschnitten, die hier vertikal übereinander angeordnet sind. Diese Bauform ist die Grundlage vieler kleiner kommerzieller Meshtastic-Antennen, etwa des **Sperrtopfdipols (Sleeved Dipole)**.

Bei einem Halbwellendipol sind beide Strahlerarme jeweils ungefähr **¼ Wellenlänge** lang. Das Strahlungsdiagramm ähnelt einem Donut: In der Horizontalen ist die Abstrahlung stärker, direkt oberhalb und unterhalb der Antenne schwächer.

### Yagi- und logarithmisch-periodische Antennen

![Gerichtete Yagi- beziehungsweise logarithmisch-periodische Antenne](bilder/yagi.jpg)

Diese speziellen Richtantennen verwenden neben den gespeisten Elementen weitere Metallelemente, die HF-Energie reflektieren oder die Richtwirkung beeinflussen. Dadurch konzentrieren sie Sende- und Empfangsleistung in einer bestimmten Richtung.

Das verbessert den nutzbaren Empfang und erhöht die Reichweite in dieser Richtung, geht aber zulasten der Rundumabdeckung.

**Eine Yagi eignet sich hervorragend für weitreichende, gerichtete Funkverbindungen.**

### Flachpanelantenne

![Flachpanel-Richtantenne](bilder/flachpanel.jpg)

Eine weitere Richtantenne, ähnlich der Yagi, aber mit gewöhnlich breiterem Strahlungsbereich und geringerem Gewinn. Ebenfalls gut geeignet für **Punkt-zu-Punkt-** und **Punkt-zu-Gebiet-Verbindungen**.

### Kollineare Dipolantenne

![Kollineare Antenne](bilder/kollinear.jpg)

Kollineare Antennen gehören möglicherweise zu den nützlichsten Bauformen für Meshtastic. Im Inneren sind mehrere Strahlerelemente so angeordnet, dass sie zusammen wie eine Gruppe von Dipolen wirken. Dadurch wird die Abstrahlung und Empfangsempfindlichkeit in der horizontalen Ebene auf Kosten der vertikalen Abdeckung erhöht.

Solche Antennen sind mit angegebenen Gewinnen von **+6, +8, +9 oder +12 dBi** erhältlich und eignen sich damit besonders für die schwachen Signale von Meshtastic-Knoten.

Diese Übersicht ist keineswegs vollständig, deckt aber die meisten für Meshtastic interessanten Antennenarten ab.

## Welche Antenne sollte ich für meinen Knoten kaufen?

Das hängt ganz davon ab, wie du den Knoten nutzen möchtest: fest zu Hause, auf dem Dachboden, im Garten oder mobil in der Tasche?

### Einsteiger mit einem kleinen Heltec-Taschenknoten

Wahrscheinlich passt eine kleine **Sperrtopf-Stabantenne** oder eine flexible Taschenantenne für **868 MHz**.

- **Stabantenne:** [Paradar 868 MHz, 5 dBi Indoor Whip](https://paradar.co.uk/products/868mhz-5dbi-indoor-whip)
- **Flexible Antenne:** [AliExpress-Angebot](https://www.aliexpress.com/item/1005008568234012.html)

Bei der flexiblen AliExpress-Antenne unbedingt die **868-MHz-Variante** auswählen.

### Fortgeschrittene: Antenne auf dem Dachboden oder am Gartenmast

Hier möchtest du wahrscheinlich mehr Gewinn (**ab +6,5 dBi**) und gute Eigenschaften im Außenbereich:

- [Paradar 868 MHz HNT LoRa Long Range, 6,5 dBi](https://paradar.co.uk/products/868mhz-hnt-lora-antenna-long-range-6-5dbi)

Die oben genannte Antenne ist für **44 £** sehr gut. Auf AliExpress findet man möglicherweise eine günstigere Antenne mit ähnlichen Eigenschaften:

- [AliExpress-Antenne](https://www.aliexpress.com/item/1005009843369548.html)

**Wichtig:** Die **55-cm-Version für 868 MHz** wählen (ungefähr **15 £**).

### Dachboden oder Garten: Noch höherer Gewinn

- [Paradar 868 MHz, 8,5 dBi](https://paradar.co.uk/products/868mhz-tuned-antenna-for-hnt-8-5dbi)

Eine absolut hervorragende Antenne (ungefähr **69 £**).

Ich habe alle oben verlinkten Antennen persönlich gekauft und verwendet und kann sie anderen Nutzern guten Gewissens empfehlen.

## Spielt die Länge des HF-Kabels zwischen Knoten und Antenne eine Rolle?

**Ja, unbedingt.** Das Kabel sollte so kurz wie möglich sein. Verluste in Kabeln und Steckverbindern summieren sich schnell. Das Signal soll auf einem möglichst kurzen, einfachen Weg vom Knoten zur Antenne gelangen, damit möglichst wenig Leistung verloren geht.

## Ich empfange keine anderen Knoten. Liegt es an meiner Antenne?

Vielleicht. Wenn du überhaupt keine anderen Knoten empfängst, ist aber wahrscheinlich eher dein **Standort** das Problem.

Setze frische Akkus ein und gehe auf den nächsten Hügel oder ein hohes Gebäude, möglichst an einen Ort mit freier Sicht bis zum Horizont. Versuche es dort erneut. Falls du weiterhin nichts empfängst, könnte tatsächlich der Knoten oder die Antenne die Ursache sein.

Prüfe aber zuerst, ob dein Knoten korrekt auf **EU868** eingestellt ist und die **LoRa-Hop-Grenze auf 7** steht.

Denk daran: Ein höherer Standort vergrößert nicht nur die Reichweite, sondern verbessert auch den Empfang weiter entfernter Knoten.

## Ich möchte die Antenne am Ende des Gartens und den Knoten im Haus betreiben

Das ist möglich, aber wahrscheinlich geht ein großer Teil des Signals verloren, bevor es den Knoten erreicht. Alle HF-Kabel verursachen Dämpfung, die sich über **10–30 m** stark summieren kann.

Berechne deshalb vorher die Leitungsverluste. Wenn mehr als **3 dB** verloren gehen, würde ich davon abraten.

Montiere den Knoten lieber direkt bei der Antenne und verbinde ihn über **WLAN oder Ethernet** mit dem Haus.

**Merke:** Ein Stromkabel ist wesentlich günstiger als ein besonders verlustarmes HF-Kabel.

---

*Deutsche Übersetzung der bereitgestellten englischen PDF-Vorlage „Antennas For Meshtastic“. Produktlinks und die im Original genannten Preise wurden beibehalten. Technische Angaben sind nicht unabhängig überprüft.*
