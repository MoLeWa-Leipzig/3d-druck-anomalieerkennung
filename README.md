# 3D-Druck-Anomalieerkennung über die Leistungsaufnahme

Erkennt auffällige 3D-Druckjobs anhand der Leistungsaufnahme des Druckers. Ablauf: Startphase abschneiden, Kurven auf den relativen Druckfortschritt normieren, PCA auf normalen Jobs trainieren und den Rekonstruktionsfehler als Anomaliescore verwenden.

Alles steckt in einem Notebook: [anomalieerkennung_pca.ipynb](anomalieerkennung_pca.ipynb). Es enthält die Ausgaben des letzten Laufs.

## Ergebnis

Grundlage sind 20 Druckjobs mit 7 verschiedenen 3D-Modellen. Die PCA wird auf 10 normalen Jobs trainiert und auf die 10 übrigen Jobs angewendet. Ergebnis auf diesen 10 Auswertungsjobs:

| tatsächlich ↓ / erkannt → | normal | anomal |
|---|---|---|
| **normal** (2 Jobs) | 2 | 0 |
| **anomal** (8 Jobs) | 0 | 8 |

![Anomaliescore je Job](docs/anomaliescore.png)

| Kennzahl | Wert |
|---|---|
| Schwelle = höchster Score eines Trainingsjobs (Row 12) | 3,69 W |
| höchster Score eines neuen normalen Jobs (Row 18) | 3,41 W |
| niedrigster Score einer Anomalie (Row 9) | 3,88 W |
| erklärte Varianz der 3 PCA-Komponenten | 91,5 % |

## Datensatz

20 Druckjobs aus drei Testserien. Die Zahlen in der Tabelle sind die Row-Nummern im Notebook.

| Modell | Training (normal) | Auswertung, normal | Auswertung, anomal |
|---|---|---|---|
| A | 0, 1, 2 | | 3 (Föhn) |
| B | 4 | | |
| C | 5, 8 | | 9 (Föhn), 11 (Tür offen) |
| D | 6 | | 7 (Tür offen), 10 (Föhn) |
| E | 12, 13 | | 14 (Föhn), 15 (Tür offen) |
| F | 16 | 18 | |
| G | | 17 | 19 (unvollständige Daten) |

Anomaliearten:

- **Föhn** (4 Jobs): Der Drucker wurde mit einem Föhn angeblasen.
- **Tür offen** (3 Jobs): Die Druckertür war geöffnet.
- **Unvollständige Daten** (1 Job): Die Daten wurden bei 5 % Drucker-Progress exportiert, bevor der Job beendet war.

Rows 0 bis 4 stammen aus Testserie 2, Rows 5 bis 16 aus Testserie 3 und Rows 17 bis 19 aus Testserie 4. Das Notebook wählt die Jobs über ihre Position unter den zeitlich sortierten `task_id`s einer Testserie aus.

## Methode

![Vorverarbeitung von vier Beispielkurven](docs/vorverarbeitung.png)

**1. Startphase abschneiden.** Vor dem eigentlichen Druck heizt der Drucker auf und kalibriert. Dieser Abschnitt wird verworfen. Der Drucker meldet seine aktuelle Phase im Feld `data.print.stg_cur`. Der erste Zeitpunkt mit `stg_cur == 0` markiert den Beginn des regulären Drucks. Das Ende ist der erste Zeitpunkt, an dem der letzte Layer erreicht ist.

**2. Auf relativen Fortschritt abbilden.** Der Drucker-Progress wird auf die Zeitstempel der Leistungsmessung interpoliert und der behaltene Abschnitt linear auf 0 bis 100 % gestreckt. Anschließend wird die Leistung an 101 festen Punkten (0, 1, …, 100 %) abgetastet. Jeder Job wird so zu einem Vektor mit 101 Werten.

**3. PCA auf normalen Jobs.** Eine PCA mit 3 Komponenten wird ausschließlich auf den 10 normalen Trainingsjobs gefittet. Die Werte werden nicht punktweise standardisiert.

**4. Rekonstruktionsfehler als Score.** Jede Kurve wird in den PCA-Raum projiziert und zurücktransformiert. Der Anomaliescore ist der mittlere Absolutbetrag der Abweichung:

$$\text{Score}_i = \frac{1}{101} \sum_{j=0}^{100} |x_{ij} - \hat x_{ij}|$$

Ein Job gilt als anomal, wenn sein Score über dem höchsten Score der Trainingsjobs liegt.

Die Anomalielabels werden nur zur Auswahl der Trainingsjobs und zur Auswertung genutzt, nie als Eingabe der PCA.

## Ausführen

### Voraussetzungen

Python 3.12 (damit getestet) und die Pakete aus [requirements.txt](requirements.txt):

```bash
python -m venv .venv
.venv\Scripts\activate          # Windows; unter Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
```

### Daten

Die Rohdaten sind nicht im Repository (zusammen etwa 2,8 GB). Benötigt werden die CSV-Exporte der Testserien 2 bis 4:

```
data/
├── test_series_2_power_data.csv
├── test_series_2_printer_data.csv
├── test_series_3_power_data.csv
├── test_series_3_printer_data.csv
├── test_series_4_power_data.csv
└── test_series_4_printer_data.csv
```

Entweder die Dateien in einen Ordner `data/` im Repository legen (er ist per `.gitignore` ausgeschlossen) oder die Umgebungsvariable `DRUCKSERIE_DATA_DIR` auf den Ordner setzen, in dem sie liegen:

```powershell
$env:DRUCKSERIE_DATA_DIR = "C:\pfad\zu\Druckserie_3"   # PowerShell
```

```bash
export DRUCKSERIE_DATA_DIR=/pfad/zu/Druckserie_3      # bash
```

Verwendete Spalten:

| Datei | Spalte | Bedeutung |
|---|---|---|
| `*_printer_data.csv` | `time` | Zeitstempel (UTC) |
| | `data.print.task_id` | ID des Druckjobs |
| | `data.print.stg_cur` | aktuelle Druckerphase, 0 = regulärer Druck |
| | `data.print.percent` | vom Drucker gemeldeter Fortschritt in % |
| | `data.print.layer_num` | aktueller Layer |
| `*_power_data.csv` | `time` | Zeitstempel (UTC) |
| | `sensor.data.obis_16_7` | momentane Wirkleistung in kW (OBIS 16.7.0), Auflösung 0,01 kW |

### Notebook starten

Interaktiv:

```bash
jupyter lab anomalieerkennung_pca.ipynb
```

Oder komplett durchlaufen lassen und die Ausgaben im Notebook aktualisieren:

```bash
jupyter nbconvert --to notebook --execute --inplace anomalieerkennung_pca.ipynb
```

Ein Lauf dauert etwa 2 bis 3 Minuten; die meiste Zeit kostet das Einlesen der rund 2 GB großen Druckerdaten von Testserie 4. Die letzte Codezelle prüft per `assert`, dass es weder False Positives noch False Negatives gibt. Andernfalls bricht der Lauf dort ab.

## Projektstruktur

```
anomalieerkennung_pca.ipynb   Vorverarbeitung, PCA, Auswertung und Abbildungen
docs/                         Abbildungen für diese README, aus dem Notebook exportiert
requirements.txt              getestete Paketversionen
data/                         Rohdaten (nicht versioniert, siehe oben)
```
