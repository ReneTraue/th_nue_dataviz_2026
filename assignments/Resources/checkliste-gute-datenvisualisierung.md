# Checkliste für gute Datenvisualisierung

*Dr. Matthias Dorner*

*Datenvisualisierung und Data Storytelling · TH Nürnberg · WS 2026/2027*  

## Präambel: Visualisierung als Teil des Data-Science-Prozesses

Eine **Datenvisualisierung** ist weder nur der letzte kosmetische Schritt einer Analyse noch bereits durch technisch korrekten Code „fertig“. Sie **verbindet Fragestellung, Datenqualität, statistische Entscheidungen, visuelle Kodierung und Kommunikation**. Fehler oder unklare Entscheidungen in einer frühen Phase – etwa beim Join, beim Nenner einer Rate oder bei der Wahl einer Modellmetrik – lassen sich durch gutes Design nicht reparieren.

**Der Prozess ist iterativ**: Visualisierungen helfen zunächst, Daten zu prüfen, Variation und Zusammenhänge zu erkunden und neue Fragen zu entwickeln. Erst wenn ein belastbarer Befund vorliegt, wird aus einer explorativen Arbeitsgrafik eine für die Zielgruppe selbsterklärende Kommunikationsgrafik. Diese Unterscheidung zwischen **Exploration** und **Kommunikation** folgt der Darstellung in *R for Data Science* ([Wickham, Çetinkaya-Rundel & Grolemund, 2023][r4ds-eda]; [Kapitel Kommunikation][r4ds-kommunikation]).

### High-Level-Prozess: von der Frage zur Veröffentlichung

```mermaid
flowchart LR
    A["Frage, Entscheidung<br/>und Zielgruppe"] --> B["Daten beschaffen<br/>Rechte & Provenienz"]
    B --> C["Prüfen, bereinigen<br/>und strukturieren"]
    C --> D["Exploration<br/>Variation & Kovariation"]
    D --> E["Statistik / Modell<br/>Metriken & Unsicherheit"]
    E --> F{"Zweck der Grafik?"}
    F -->|Exploration| G["Viele schnelle Varianten<br/>Hypothesen prüfen"]
    G --> D
    F -->|Kommunikation| H["Chart wählen<br/>Aussage & Vergleich"]
    H --> I["Gestalten<br/>Theme, Declutter, Annotation"]
    I --> J["Validieren<br/>Lesetest & Barrierefreiheit"]
    J --> K["Reproduzierbar veröffentlichen<br/>Quelle, Code & Version"]
    K --> L["Feedback<br/>und Monitoring"]
    L -. neue Frage / neue Daten .-> A
```

### So verwendest du die Checkliste

Öffne deine Datenvisualisierung in der Größe und im Medium, in dem das Publikum sie tatsächlich sieht. Hake jede zutreffende Frage erst ab, wenn du sie anhand der Datenvisualisierung, der Daten oder des Codes mit **Ja** beantworten kannst. Markiere nicht anwendbare Fragen als „n. a.“. Notiere bei offenen Punkten eine konkrete Änderung und prüfe danach die neue Version.

Wichtig: Nicht jede Arbeitsgrafik muss publikationsreif sein. Es kommt auf den Zweck an: 

- **Exploration:** schnell, leichtgewichtig und variantenreich arbeiten; Verteilungen, Ausreißer, alternative Transformationen, Parameter und Teilgruppen sichtbar machen; vorläufige Beschriftungen sind akzeptabel. Ziel ist Erkenntnisgewinn, nicht dekorative Perfektion.
- **Kommunikation:** Auswahl begründen, Aussage und Kontext klar machen, ein konsistentes Theme verwenden, visuelles Rauschen entfernen (*declutter*), gezielt annotieren, Unsicherheit erklären und barrierefrei für die Zielgruppe gestalten.

## 1. Fragestellung, Verwendungsmodus und Aussage

- [ ] Kann ich Fragestellung, Zielgruppe und die dadurch unterstützte Entscheidung in je einem Satz benennen?
- [ ] Ist klar, ob die aktuelle Grafik der **Exploration** oder der **Kommunikation eines belastbaren Ergebnisses** dient?
- [ ] Erzeuge ich in der Exploration mehrere plausible Ansichten, Parameterwerte und Vergleichsgruppen, statt nur die anschaulichste Grafik auszuwählen?
- [ ] Prüfe ich in der Exploration systematisch Variation, ungewöhnliche Werte und Kovariation sowie mögliche Erklärungen und Datenprobleme?
- [ ] Ist eine Kommunikationsgrafik für Menschen ohne mein Analysevorwissen möglichst selbsterklärend und professionell ausgearbeitet?
- [ ] Findet die Zielgruppe den Wert, Vergleich oder das Muster, das sie zur Beantwortung der Frage braucht?
- [ ] Benennt der Titel bei einer Arbeitsgrafik das Thema bzw. die Frage und bei einer Kommunikationsgrafik möglichst den zentralen Befund?
- [ ] Unterscheide ich klar zwischen Beschreibung, Zusammenhang, Vorhersage und kausaler Erklärung?
- [ ] Kann ich eine Aussage über Ursache und Wirkung mit Forschungsdesign und Identifikationsstrategie begründen?

*Zum Nachlesen* · [R4DS: Exploratory Data Analysis][r4ds-eda] · [R4DS: Communication][r4ds-kommunikation] · [Healy & Moody (2014)][healy-moody] · [Gelman & Unwin (2013)][gelman-unwin] · [Hullman & Diakopoulos (2011)][hullman]

## 2. End-to-End-Datenprozess, Qualität und Reproduzierbarkeit

- [ ] Sind Datenquelle, Erhebungszweck, Lizenz bzw. Nutzungsrechte, Abrufdatum und Datenversion dokumentiert?
- [ ] Ist klar, wen oder was eine Beobachtung repräsentiert und für welche Grundgesamtheit, Zeit und Region Aussagen gelten?
- [ ] Habe ich Definitionen, Datentypen, Einheiten, Wertebereiche, Dubletten, fehlende Werte und Kodierungen geprüft?
- [ ] Habe ich bei Filtern, Aggregationen, Joins und Umformungen die erwarteten Zeilen- bzw. Fallzahlen kontrolliert?
- [ ] Sind Bereinigung, Ausschlüsse, Imputation, Gewichtung, Feature Engineering und Aggregation nachvollziehbar dokumentiert?
- [ ] Habe ich auffällige Werte zuerst fachlich und gegen die Quelldaten geprüft, statt sie automatisch zu entfernen?
- [ ] Prüfen automatisierbare Tests zentrale Annahmen, etwa eindeutige Schlüssel, zulässige Wertebereiche, Summen und erwartete Kategorien?
- [ ] Bleiben unveränderte Rohdaten erhalten, während aufbereitete Daten und Grafiken reproduzierbar aus Code erzeugt werden?
- [ ] Sind Code, Abhängigkeiten, Parameter, Zufallszustände und relevante Software- bzw. Modellversionen so dokumentiert, dass die Analyse erneut ausgeführt werden kann?
- [ ] Sind Datenschutz, Datenminimierung, Einwilligung, Re-Identifikationsrisiken und sensible Merkmale angemessen berücksichtigt?
- [ ] Habe ich geprüft und dokumentiert, welche Gruppen oder Fälle in den Daten fehlen, unterrepräsentiert oder systematisch anders gemessen sind?
- [ ] Passt die Ausgabe technisch zum Zielmedium, etwa statisch oder interaktiv, Bildschirm oder Druck, Desktop oder mobil?

*Zum Nachlesen* · [R4DS: Whole Game][r4ds-whole-game] · [Wilson et al. (2017)][wilson] · [Gebru et al. (2021)][gebru] · [Munzner (2009)][munzner]

## 3. Statistical Literacy: Messgröße, Vergleichbarkeit und Unsicherheit

### Absolute oder normalisierte Werte

- [ ] Beantwortet die gezeigte Messgröße tatsächlich die Frage: **Gesamtumfang**, **Anteil**, **Rate**, **Dichte**, **Index**, **Wachstum** oder **Differenz**?
- [ ] Habe ich bewusst entschieden, ob absolute Zahlen oder normalisierte Werte nötig sind – statt die verfügbare Variable ungeprüft zu übernehmen?
- [ ] Ist der Nenner fachlich sinnvoll und sichtbar beschriftet, etwa BIP pro Kopf, Fälle pro 100.000 Einwohner, Einwohner pro Quadratkilometer, Werte pro Haushalt bzw. Erwerbstätigen oder Ereignisse pro Zeiteinheit?
- [ ] Sind bei Länder-, Regions- oder Organisationsvergleichen unterschiedliche Populationsgrößen, Flächen, Altersstrukturen, Expositionen, Kaufkraft und Preisniveaus berücksichtigt, sofern sie für die Frage relevant sind?
- [ ] Zeige ich zusätzlich absolute Zahlen, wenn neben dem relativen Risiko auch Umfang, Ressourcenbedarf oder Gesamtbelastung entscheidungsrelevant sind?
- [ ] Sind Zähler und Nenner zeitlich, räumlich und inhaltlich kompatibel und stammen sie aus vergleichbaren Definitionen?
- [ ] Sind bei Anteilen und Raten die Bezugsgruppe sowie bei Indizes Basisjahr und Basiswert angegeben?
- [ ] Sind nominale Geldwerte bei Zeitvergleichen gegebenenfalls inflationsbereinigt und internationale Geldwerte bei Bedarf kaufkraftbereinigt?
- [ ] Habe ich geprüft, ob Aggregation oder Normalisierung relevante Unterschiede verdeckt, etwa durch Simpson-Paradox, ökologischen Fehlschluss oder kleine Nenner?

### Zusammenfassung, Streuung und Unsicherheit

- [ ] Passt die Zusammenfassung zur Verteilung und Frage, etwa Median statt Mittelwert bei starker Schiefe?
- [ ] Zeige ich neben einem Lagewert auch relevante Streuung, Verteilung oder einzelne Beobachtungen, sofern dies für die Aussage wichtig ist?
- [ ] Sind Stichprobengröße bzw. Fallzahl und relevante Unsicherheit sichtbar oder leicht auffindbar?
- [ ] Ist erklärt, ob Intervalle Streuung, Messunsicherheit, Konfidenz-, Vorhersage- oder glaubwürdige Intervalle darstellen?
- [ ] Sind fehlende oder unterdrückte Werte, Änderungen der Definition bzw. Erhebungsmethode und Strukturbrüche erkennbar?
- [ ] Mache ich sichtbar, wenn ein anderer plausibler Zeitraum, Nenner, Schwellenwert oder eine andere Vergleichsgruppe den Befund verändert?
- [ ] Berücksichtige ich bei vielen getesteten Gruppen, Zeitpunkten oder Hypothesen das Risiko zufälliger auffälliger Befunde?
- [ ] Ist die für den Vergleich wichtige Streuung sichtbar, ohne einzelne Personen identifizierbar zu machen?

*Zum Nachlesen* · [Dougherty & Ilyankou: Normalisierung von Choroplethenkarten][choroplethen] · [Healy (2019)][healy] · [Beecham (2025)][beecham] · [Hehman & Xie (2021)][hehman-xie] · [Weissgerber et al. (2015)][weissgerber] · [Wilke (2019), Unsicherheit][wilke-unsicherheit]

## 4. Visual Literacy: Zweck und Diagrammtyp

### Vom Visualisierungszweck zur Chart-Wahl

- [ ] Kann ich die wichtigste visuelle Aufgabe benennen: **Mengen vergleichen**, **Rangfolge**, **Abweichung**, **Verteilung**, **Zusammenhang**, **Veränderung über Zeit**, **Anteil am Ganzen**, **räumliches Muster**, **Fluss** oder **Unsicherheit**?
- [ ] Passt der Diagrammtyp zu dieser Aufgabe, zu den Variablentypen und zur Anzahl der Beobachtungen?
- [ ] Habe ich mit einem Chart-Verzeichnis mindestens eine plausible Alternative geprüft, etwa im [Directory of Visualizations von Wilke][wilke-verzeichnis] oder im [Visual Vocabulary von Andy Kriebel][tableau-vocabulary]?
- [ ] Erleichtert die gewählte Grafik genau den Vergleich, den das Publikum durchführen soll, und nicht nur einen weniger wichtigen Nebenvergleich?
- [ ] Nutze ich Position auf einer gemeinsamen Skala für präzise Vergleiche, bevor ich schwerer vergleichbare Kodierungen wie Fläche, Winkel, Volumen oder mehrere Farbnuancen einsetze?
- [ ] Zeige ich Kategorien bzw. Rangfolgen mit einer sinnvollen Balken-, Punkt- oder Lollipop-Darstellung und einer vergleichsfördernden Sortierung?
- [ ] Zeige ich Verteilungen mit Histogramm, Dichte, ECDF, Box-/Violinplot oder Rohdatenpunkten, statt sie nur auf einen Mittelwertbalken zu reduzieren?
- [ ] Verwende ich Linien nur für sinnvoll geordnete bzw. kontinuierliche Verläufe und nicht für ungeordnete Kategorien?
- [ ] Zeige ich Beziehungen zwischen quantitativen Variablen mit einer geeigneten Punkt-, Dichte- oder Binning-Darstellung und vermeide eine kausale Lesart bloßer Korrelation?
- [ ] Nutze ich eine Karte nur dann, wenn die räumliche Lage oder Struktur Teil der Frage ist; wäre für einen reinen Größenvergleich eine sortierte Rangliste besser?
- [ ] Ist bei Anteilen am Ganzen die Summe tatsächlich sinnvoll und lassen sich die relevanten Teile ausreichend genau vergleichen?
- [ ] Ist Unsicherheit mit Intervallen, Bändern, Verteilungen oder Modellziehungen so dargestellt, dass sie nicht mit Datenstreuung verwechselt wird?
- [ ] Verwende ich Small Multiples oder direkte Überlagerung so, dass Teilgruppen fair und auf vergleichbaren Skalen beurteilt werden können?
- [ ] Kann ich begründen, welche Erkenntnis eine komplexe, animierte oder dreidimensionale Darstellung gegenüber einer einfacheren statischen 2D-Grafik erleichtert?

*Zum Nachlesen* · [Wilke (2019), Directory of Visualizations][wilke-verzeichnis] · [Financial Times, Visual Vocabulary][ft-vocabulary] · [Kriebel, Visual Vocabulary in Tableau][tableau-vocabulary] · [Cleveland & McGill (1984)][cleveland] · [Heer & Bostock (2010)][heer-bostock]

## 5. Skalen, Proportionen und visuelle Integrität

- [ ] Entsprechen grafische Beziehungen den Daten, etwa Überlappungen in einem Venn-Diagramm den tatsächlichen Schnittmengen?
- [ ] Hat ein Symbol für den doppelten Wert auch die doppelte **Fläche** – nicht den doppelten Radius oder Durchmesser?
- [ ] Beginnen Balken und gefüllte Flächen, die Mengen repräsentieren, bei null?
- [ ] Sind Achsenrichtung, Skalentyp und Transformation eindeutig beschriftet, und kann ich einen vergrößerten Ausschnitt fachlich begründen?
- [ ] Verändert eine logarithmische, indexierte oder anderweitig transformierte Skala die Interpretation nicht unbemerkt?
- [ ] Habe ich ein Histogramm mit verschiedenen sinnvollen Klassenbreiten geprüft und bei ungleichen Breiten die Balkenfläche proportional zur Häufigkeit gewählt?
- [ ] Nutzen direkt verglichene Teilgrafiken dieselbe Skala oder ist eine absichtlich freie Skala unübersehbar kenntlich gemacht?
- [ ] Sind dichte Bereiche und Ausreißer auch bei vielen überlagerten Punkten erkennbar, etwa durch Transparenz, Jitter, Binning oder Konturen?
- [ ] Wirken zwei Reihen auch dann ähnlich, wenn ich die Grenzen ihrer getrennten y-Achsen plausibel ändere; kann ich eine gemeinsame Skala oder direkte Transformation verwenden?
- [ ] Sind Seitenverhältnis und Projektion so gewählt, dass Steigungen, Flächen und räumliche Beziehungen nicht irreführend wirken?
- [ ] Vermeide ich abgeschnittene Symbole, perspektivische Verzerrung, unnötige 3D-Effekte und dekorative Flächen, die keine Daten tragen?

*Zum Nachlesen* · [Cleveland & McGill (1984)][cleveland] · [Heer & Bostock (2010)][heer-bostock] · [Wickham (2010)][wickham] · [Wilke (2019), Proportionalität][wilke-proportionen] · [Bergstrom & West (2017), Calling Bullshit, Lecture 6][cb-reihe]

## 6. Kommunikation, Gestaltung und Barrierefreiheit

### Beschriftung, Aufbau und Decluttering

- [ ] Sind Messgröße, Einheit, Zeitraum, Grundgesamtheit sowie die Bedeutung von Farben, Linien und Symbolen direkt ablesbar?
- [ ] Ersetzt der Titel „Diagramm von X und Y“ durch eine Frage, einen Kontext oder – bei Kommunikation – einen von den Daten gestützten Befund?
- [ ] Lenken Annotationen, Hervorhebungen und Referenzlinien den Blick auf die Werte, die für die Aussage relevant sind?
- [ ] Sind Quellen-, Methoden- und Unsicherheitshinweise knapp, aber ausreichend und in der finalen Ausgabe lesbar?
- [ ] Entfernt das Theme visuelles Rauschen, ohne Orientierung, Vergleichbarkeit oder notwendige Kontextinformation zu verlieren?
- [ ] Haben Rasterlinien, Rahmen, Hintergründe, Legenden und Dezimalstellen jeweils eine erkennbare Funktion?
- [ ] Sind Kategorien logisch oder nach einem für die Frage relevanten Wert sortiert?
- [ ] Sind direkt beschriftete Datenreihen möglich, sodass unnötiges Hin- und Hersehen zur Legende entfällt?
- [ ] Ist die visuelle Hierarchie klar: zentrale Aussage zuerst, Kontext danach, Details bei Bedarf?
- [ ] Bleibt die Gestaltung über mehrere Grafiken konsistent, ohne explorative Unterschiede künstlich zu vereinheitlichen?

### Farbe, Kontrast und Zugänglichkeit

- [ ] Passen die Farben semantisch zu Gruppen, geordneten Werten oder Abweichungen von einem Referenzwert?
- [ ] Hat dieselbe Farbe in allen Teilgrafiken dieselbe Bedeutung?
- [ ] Ist eine farbfehlsichtige bzw. kontrastreiche Palette gewählt und werden wichtige Unterschiede nicht ausschließlich durch Farbe kodiert?
- [ ] Kann ich die wichtigsten Gruppen oder Muster in Graustufen noch erkennen?
- [ ] Sind Text, Linien, Symbole und interaktive Fokusmarkierungen vor ihrem Hintergrund klar erkennbar?
- [ ] Sind Schriftgrößen und Abstände in der tatsächlichen Ausgabegröße sowie auf kleinen Bildschirmen lesbar?
- [ ] Erklärt der Alternativtext Thema, Diagrammtyp, zentrale Aussage und relevante Unsicherheit, und gibt es bei Bedarf eine zugängliche Datentabelle?

*Zum Nachlesen* · [R4DS: Communication][r4ds-kommunikation] · [Nussbaumer Knaflic (2015)][knaflic] · [Wilke (2019), Farbe][wilke-farbe] · [W3C, WCAG 2.2][wcag] · [W3C, komplexe Bilder][komplexe-bilder]

## 7. Zusatzmodule

### Karten und räumliche Vergleiche

- [ ] Ist eine Karte für die Frage informativer als ein sortiertes Balken- oder Punktdiagramm?
- [ ] Passen Gebietsebene, räumliche Auflösung und Projektion zur Frage?
- [ ] Verwende ich bei Choroplethen in der Regel eine fachlich sinnvolle Rate, Dichte oder einen Anteil statt Rohsummen, damit nicht nur Bevölkerung oder Gebietsgröße sichtbar wird?
- [ ] Zeige ich absolute Werte zusätzlich oder in einer zweiten Darstellung, wenn auch Gesamtbelastung oder Ressourcenbedarf relevant sind?
- [ ] Passt der Nenner zum Phänomen, etwa Einwohner für Krankheitsraten, Fläche für Bevölkerungsdichte oder tatsächliche Exposition für Unfallrisiken?
- [ ] Zeigt die Legende Einheit, Klassengrenzen und Datenlücken, und gelten bei Kartenvergleichen dieselben Farbklassen?
- [ ] Sind kleine Fallzahlen bzw. instabile Raten gekennzeichnet und Unsicherheit oder Glättung erklärt?
- [ ] Habe ich geprüft, ob sich der Befund bei anderen Klassengrenzen, Gebietsgrenzen oder Gebietsebenen verändert (MAUP)?

*Zum Nachlesen* · [Dougherty & Ilyankou, Choroplethenkarten][choroplethen] · [Wilke (2019), Geodaten][wilke-geodaten] · [Jelinski & Wu (1996), MAUP][jelinski-wu]

### Interaktion

- [ ] Erkenne ich in der Startansicht, was die Grafik zeigt und welche Interaktion mir weiterhilft?
- [ ] Ist wichtige Information nicht ausschließlich hinter Hover, Scrollen oder einer versteckten Interaktion zugänglich?
- [ ] Sehe ich, welche Filter wirken, und kann ich sie zurücksetzen?
- [ ] Bleiben Skalen, Einheiten und Vergleichsbasis nach einer Interaktion klar?
- [ ] Erreiche ich wichtige Informationen und Bedienelemente per Tastatur und auf einem kleinen Bildschirm?
- [ ] Gibt es für Archivierung, Druck und Barrierefreiheit bei Bedarf eine statische Alternative oder Datentabelle?

*Zum Nachlesen* · [Segel & Heer (2010)][segel-heer] · [W3C, WCAG 2.2][wcag]

### Animation

- [ ] Hilft die Bewegung dabei, dieselbe Gruppe oder ein Muster über die Zeit zu verfolgen?
- [ ] Sind Zeitpunkt, Skalen und Gruppen in jedem Einzelbild eindeutig erkennbar und bleiben Bezugspunkte stabil?
- [ ] Kann ich pausieren, Einzelbilder ansehen oder eine statische Ansicht nutzen?
- [ ] Ist die Abspielgeschwindigkeit langsam genug zum Verstehen und löst Bewegung nicht unnötig Aufmerksamkeit oder Beschwerden aus?

*Zum Nachlesen* · [Robertson et al. (2008)][robertson] · [W3C, WCAG 2.2][wcag]


### Exkurs: KI-, Machine-Learning- und Modellvisualisierungen

- [ ] Ist klar, ob ich Daten, Modellstruktur bzw. Parameter, Vorhersagen, Modellgüte oder Auswirkungen einer Entscheidung visualisiere?
- [ ] Sind Zielvariable, Analyseeinheit, Vorhersagehorizont und – bei Klassifikation – positive Klasse eindeutig definiert?
- [ ] Passt die Metrik zum Anwendungsziel und zu den Kosten verschiedener Fehler, statt nur gewählt zu sein, weil sie Standard ist?
- [ ] Zeige ich bei unausgeglichenen Klassen nicht nur Accuracy, sondern geeignete Größen wie Precision, Recall/Sensitivität, Spezifität, F1, Precision-Recall-Kurve und die Confusion Matrix?
- [ ] Passen bei Regression oder Prognosen Fehlermaß und Skala zur Frage, etwa MAE, RMSE, relativer Fehler, Quantilfehler oder Vorhersageintervall?
- [ ] Werden probabilistische Vorhersagen mit geeigneten Scores und einer Kalibrierungsdarstellung beurteilt, wenn Wahrscheinlichkeiten entscheidungsrelevant sind?
- [ ] Zeige ich eine verständliche Baseline und den Mehrwert gegenüber einer einfachen Regel oder einem Nullmodell?
- [ ] Beruhen Leistungswerte auf nicht zum Training verwendeten Daten bzw. geeigneter Cross-Validation und ist Data Leakage ausgeschlossen?
- [ ] Zeige ich neben Mittelwerten auch Streuung über Folds, Seeds, Zeiträume oder relevante Teilgruppen sowie die jeweilige Fallzahl?
- [ ] Sind Entscheidungsschwelle und dadurch entstehende Trade-offs sichtbar, statt nur eine scheinbar feste Modellgüte zu berichten?
- [ ] Sind Modellparameter oder Regressionskoeffizienten mit Einheit bzw. Skalierung, Referenzkategorie, Transformation und Unsicherheitsintervall beschriftet?
- [ ] Werden Koeffizienten, Feature Importance, SHAP-, Partial-Dependence- oder ähnliche Erklärwerte nicht automatisch als kausale Effekte interpretiert?
- [ ] Ist bei Feature Importance klar, welche Methode, Datenbasis und Modellversion verwendet wurden und ob Richtung, Stärke oder nur Rangfolge ablesbar ist?
- [ ] Prüfe ich Fehler und Güte für relevante Gruppen, ohne kleine Fallzahlen zu überinterpretieren oder durch die Darstellung Personen offenzulegen?
- [ ] Dokumentiere ich Trainingsdaten, Modellversion, Evaluationszeitpunkt und bekannte Grenzen, damit die Grafik nicht mehr Sicherheit vermittelt als das Modell besitzt?

*Zum Nachlesen* · [scikit-learn: Metriken und Scoring][sklearn-metriken] · [scikit-learn: Cross-Validation][sklearn-cv] · [scikit-learn: Kalibrierung][sklearn-kalibrierung] · [scikit-learn: Data Leakage][sklearn-fallstricke] · [Saito & Rehmsmeier (2015)][saito-rehmsmeier] · [Molnar, Interpretable Machine Learning][molnar] · [Gebru et al. (2021)][gebru]

## 8. Abschlussprüfung: Exploration oder professionelle Kommunikation

Wähle für die **aktuelle Grafik** genau einen Abschluss-Pfad. Eine Kommunikationsgrafik baut normalerweise auf einer abgeschlossenen Exploration auf; sie benötigt darüber hinaus jedoch eine gezielte Ausarbeitung für Menschen, die die Analyse und die Daten nicht so gut kennen wie du.

- [ ] **Pfad A – Exploration:** Die Grafik ist ein internes Erkenntniswerkzeug; die Explorationsmaßgaben unten sind erfüllt.
- [ ] **Pfad B – Kommunikation:** Ein belastbarer Befund soll einer definierten Zielgruppe vermittelt werden; die Kommunikationsmaßgaben unten sind erfüllt.

### Pfad A – Exploration abgeschlossen

- [ ] Hat jede Arbeitsgrafik eine konkrete Frage, und erzeugt jede Antwort plausible Folgefragen im iterativen EDA-Zyklus?
- [ ] Habe ich die Variation der zentralen Variablen untersucht: typische, seltene und unmögliche Werte, Lücken, Schiefe, Mehrgipfligkeit und mögliche Cluster?
- [ ] Habe ich ungewöhnliche und fehlende Werte fachlich geprüft und zwischen Datenfehler, Kodierung, Extremfall und potenziell neuer Erkenntnis unterschieden?
- [ ] Habe ich sensible Ergebnisse mit und ohne begründet behandelte Ausreißer verglichen und Bereinigungsschritte dokumentiert?
- [ ] Habe ich relevante Kovariation für alle vorkommenden Kombinationen untersucht – kategorial–numerisch, kategorial–kategorial und numerisch–numerisch?
- [ ] Sind Gruppen trotz unterschiedlicher Fallzahlen fair vergleichbar, etwa durch Dichten, Anteile, geeignete Facetten oder zusätzlich ausgewiesene Fallzahlen?
- [ ] Habe ich Overplotting und verdeckte Strukturen mit Transparenz, Jitter, 2D-Binning, Hexbins oder einer anderen geeigneten Ansicht geprüft?
- [ ] Bleiben auffällige Muster bei plausiblen Änderungen von Bin-Breite, Transformation, Skala, Gruppierung, Zeitraum und Teilgruppe bestehen?
- [ ] Habe ich bei einem Muster gefragt, ob es Zufall sein könnte, wie stark es ist, welche Drittvariablen es erklären und ob es sich zwischen Teilgruppen verändert?
- [ ] Habe ich bei Bedarf Modelle und Residuen als weitere Explorationswerkzeuge genutzt, ohne ein exploratives Muster als bestätigten oder kausalen Befund auszugeben?
- [ ] Sind Erkenntnisse, Sackgassen, Datenprobleme, offene Fragen und die nächste Analysehandlung so notiert, dass die Exploration nachvollziehbar fortgesetzt werden kann?
- [ ] Habe ich bewusst auf zeitaufwendige Gestaltung verzichtet, die den Erkenntnisgewinn nicht verbessert, dabei aber eindeutige Variablen-, Einheiten- und Variantenkennzeichnungen beibehalten?

*Zum Nachlesen* · [R4DS: Exploratory Data Analysis][r4ds-eda]

### Pfad B – professionelle Kommunikation abgeschlossen

#### Labels

- [ ] Fasst der Titel den zentralen Befund zusammen, statt lediglich den Diagrammtyp oder die dargestellten Variablen zu nennen?
- [ ] Ergänzt der Untertitel den notwendigen Kontext, und nennt die Caption mindestens Datenquelle sowie bei Bedarf Methode, Datenstand oder Urheberschaft?
- [ ] Sind Achsen- und Legendentitel ausgeschrieben, zielgruppengerecht formuliert und einschließlich Einheiten verständlich – ohne interne Variablennamen oder unerklärte Abkürzungen?

#### Annotations

- [ ] Markieren direkte Labels, kurze Texte, Referenzlinien, Pfeile oder hervorgehobene Bereiche gezielt die Beobachtungen und Muster, die für die Aussage wichtig sind?
- [ ] Sind Annotationen sparsam, eindeutig zugeordnet und ohne Überdeckung lesbar, und bleiben Datenpunkte sowie Unsicherheit weiterhin sichtbar?
- [ ] Ersetzen direkte Beschriftungen eine Legende, wenn dies Blickwege verkürzt und die Grafik verständlicher macht?

#### Scales und Legends

- [ ] Passen Skalentyp und Transformation zum Datentyp und zur Aussage, und sind Transformationen für das Publikum erkennbar?
- [ ] Sind Achsenmarken (*breaks*), Datumsintervalle, Zahlenformat, Dezimalstellen und Einheiten so gewählt, dass relevante Werte leicht abgelesen werden können?
- [ ] Nutzt die Farb- bzw. Füllskala eine zur Semantik passende diskrete, sequenzielle oder divergierende Palette, die auch bei Farbfehlsichtigkeit und in Graustufen funktioniert?
- [ ] Wurde zum Zoomen der sichtbare Ausschnitt verändert, ohne unbemerkt Daten zu entfernen oder dadurch Statistiken und Glättungen neu zu berechnen?
- [ ] Haben Legenden einen aussagekräftigen Titel, eine logische Reihenfolge und trotz Transparenz, kleiner Symbole oder dünner Linien gut erkennbare Schlüssel?
- [ ] Passt die Position und Ausrichtung der Legende zum Seitenverhältnis und Lesefluss; sind redundante Legenden entfernt bzw. bei mehreren Teilgrafiken zusammengeführt?
- [ ] Verwenden gemeinsam verglichene Teilgrafiken konsistente Skalen, Farben und Legendencodes oder kennzeichnen begründete Abweichungen unübersehbar?

#### Themes und Layout

- [ ] Unterstützt das Theme Zielmedium, Zielgruppe und gegebenenfalls Corporate- bzw. Publikationsvorgaben, ohne die Daten zu überdecken?
- [ ] Erzeugen Schriftgrößen, Schriftschnitte, Abstände, Rasterlinien, Hintergrund und Kontrast eine klare visuelle Hierarchie und entfernen entbehrliches visuelles Rauschen?
- [ ] Sind Titel, Untertitel, Plotbereich, Legende und Caption sauber ausgerichtet und in der tatsächlichen Ausgabegröße lesbar?
- [ ] Sind mehrere Diagramme in einer sinnvollen Lesereihenfolge angeordnet, angemessen dimensioniert und mit gemeinsamen Titeln, Captions und Legenden versehen, wo dies den Vergleich erleichtert?
- [ ] Ist die fertige Grafik für die Zielgruppe ohne mündliche Erklärung möglichst selbsterklärend?

*Zum Nachlesen* · [R4DS: Communication – Labels, Annotations, Scales, Themes und Layout][r4ds-kommunikation]

### Gemeinsame Schlusskontrolle

- [ ] Stimmen stichprobenartig abgelesene Werte mit Quelldaten und Auswertung überein, einschließlich Filter, Aggregation, Gewichtung und Rundung?
- [ ] Habe ich die Grafik mit Extremfällen, fehlenden Werten und unerwarteten Kategorien getestet?
- [ ] Kann jemand aus der Zielgruppe bzw. dem Analyseteam sagen, was die Grafik zeigt, woran das erkennbar ist und welche Unsicherheit bleibt?
- [ ] Habe ich beobachtete Missverständnisse behoben und die überarbeitete Grafik erneut testen lassen?
- [ ] Habe ich die finale Exportdatei – nicht nur die Arbeitsansicht – auf Lesbarkeit, Zuschnitt, Farben, Links und Dateigröße geprüft?
- [ ] Lässt sich die veröffentlichte oder gespeicherte Grafik aus den dokumentierten Daten und dem Code erneut erzeugen?
- [ ] Sind Datenstand, Quellen, Urheberschaft, Lizenz, Methodenhinweise und gegebenenfalls ein Korrekturkontakt angegeben?
- [ ] Ist geregelt, ob und wann Daten bzw. Modell aktualisiert werden und wie veraltete oder korrigierte Versionen kenntlich gemacht werden?

*Zum Nachlesen* · [R4DS: Exploratory Data Analysis][r4ds-eda] · [R4DS: Communication][r4ds-kommunikation] · [Munzner (2009)][munzner] · [Wilson et al. (2017)][wilson] · [W3C, komplexe Bilder][komplexe-bilder]

## Literatur und Ressourcen

### Data-Science-Prozess, Exploration und Reproduzierbarkeit

- Gebru, T., Morgenstern, J., Vecchione, B., Vaughan, J. W., Wallach, H., Daumé III, H., & Crawford, K. (2021). Datasheets for datasets. *Communications of the ACM, 64*(12), 86–92. [DOI][gebru]
- Wickham, H., Çetinkaya-Rundel, M., & Grolemund, G. (2023). *R for Data Science* (2. Aufl.). O’Reilly. [Whole Game][r4ds-whole-game] · [Exploratory Data Analysis][r4ds-eda] · [Communication][r4ds-kommunikation]
- Wilson, G., Bryan, J., Cranston, K., Kitzes, J., Nederbragt, L., & Teal, T. K. (2017). Good enough practices in scientific computing. *PLOS Computational Biology, 13*(6), e1005510. [DOI][wilson]

### Sozialwissenschaftliche Datenvisualisierung und Statistik

- Beecham, R. (2025). *Visualization for Social Data Science*. Chapman & Hall/CRC. [Online-Buch][beecham]
- Gelman, A., & Unwin, A. (2013). Infovis and statistical graphics: Different goals, different looks. *Journal of Computational and Graphical Statistics, 22*(1), 2–28. [DOI][gelman-unwin]
- Healy, K. (2019). *Data Visualization: A Practical Introduction*. Princeton University Press. [Verlag][healy]
- Healy, K., & Moody, J. (2014). Data visualization in sociology. *Annual Review of Sociology, 40*, 105–128. [DOI][healy-moody]
- Hehman, E., & Xie, S. Y. (2021). Doing better data visualization. *Advances in Methods and Practices in Psychological Science, 4*(4). [DOI][hehman-xie]
- Jelinski, D. E., & Wu, J. (1996). The modifiable areal unit problem and implications for landscape ecology. *Landscape Ecology, 11*, 129–140. [DOI][jelinski-wu]
- Weissgerber, T. L., Milic, N. M., Winham, S. J., & Garovic, V. D. (2015). Beyond bar and line graphs: Time for a new data presentation paradigm. *PLOS Biology, 13*(4), e1002128. [Artikel][weissgerber]

### Wahrnehmung, Gestaltung und Storytelling

- Cleveland, W. S., & McGill, R. (1984). Graphical perception: Theory, experimentation, and application to the development of graphical methods. *Journal of the American Statistical Association, 79*(387), 531–554. [DOI][cleveland]
- Heer, J., & Bostock, M. (2010). Crowdsourcing graphical perception: Using Mechanical Turk to assess visualization design. *Proceedings of CHI 2010*, 203–212. [DOI][heer-bostock]
- Hullman, J., & Diakopoulos, N. (2011). Visualization rhetoric: Framing effects in narrative visualization. *IEEE Transactions on Visualization and Computer Graphics, 17*(12), 2231–2240. [DOI][hullman]
- Munzner, T. (2009). A nested model for visualization design and validation. *IEEE Transactions on Visualization and Computer Graphics, 15*(6), 921–928. [DOI][munzner]
- Nussbaumer Knaflic, C. (2015). *Storytelling with Data: A Data Visualization Guide for Business Professionals*. Wiley. [Verlag][knaflic]
- Robertson, G., Fernandez, R., Fisher, D., Lee, B., & Stasko, J. (2008). Effectiveness of animation in trend visualization. *IEEE Transactions on Visualization and Computer Graphics, 14*(6), 1325–1332. [Artikel][robertson]
- Segel, E., & Heer, J. (2010). Narrative visualization: Telling stories with data. *IEEE Transactions on Visualization and Computer Graphics, 16*(6), 1139–1148. [DOI][segel-heer]
- Wickham, H. (2010). A layered grammar of graphics. *Journal of Computational and Graphical Statistics, 19*(1), 3–28. [DOI][wickham]
- Wilke, C. O. (2019). *Fundamentals of Data Visualization*. O’Reilly. [Online-Buch][wilke] · [Directory of Visualizations][wilke-verzeichnis]

### KI, Machine Learning und Modellbewertung

- Molnar, C. *Interpretable Machine Learning: A Guide for Making Black Box Models Explainable*. [Online-Buch][molnar]
- Saito, T., & Rehmsmeier, M. (2015). The precision-recall plot is more informative than the ROC plot when evaluating binary classifiers on imbalanced datasets. *PLOS ONE, 10*(3), e0118432. [DOI][saito-rehmsmeier]
- scikit-learn Developers. *User Guide*. [Metriken und Scoring][sklearn-metriken] · [Cross-Validation][sklearn-cv] · [Wahrscheinlichkeitskalibrierung][sklearn-kalibrierung] · [Häufige Fallstricke und Data Leakage][sklearn-fallstricke]

### Praktische Leitfäden und Chart-Verzeichnisse

- Bergstrom, C. T., & West, J. (2017). *Calling Bullshit*, Lecture 6: Data Visualization. University of Washington. [Vorlesungsaufzeichnungen][cb-reihe]
- Dougherty, J., & Ilyankou, I. *Hands-On Data Visualization*. [Online-Buch][dougherty] · [Choroplethenkarten und Bezugsgrößen][choroplethen]
- Financial Times Visual Journalism Team. *Visual Vocabulary*. [Poster und Materialien][ft-vocabulary]
- Kriebel, A. *Visual Vocabulary*. Interaktive Tableau-Umsetzung des Visual Vocabulary. [Tableau Public][tableau-vocabulary]
- W3C Web Accessibility Initiative. [Web Content Accessibility Guidelines (WCAG) 2.2][wcag] · [Tutorial zu komplexen Bildern][komplexe-bilder]

[beecham]: https://vis4sds.github.io/vis4sds/
[cb-reihe]: https://www.callingbullshit.org/videos.html
[choroplethen]: https://handsondataviz.org/normalize-choropleth.html
[cleveland]: https://doi.org/10.1080/01621459.1984.10478080
[dougherty]: https://handsondataviz.org/
[ft-vocabulary]: https://github.com/Financial-Times/chart-doctor/tree/main/visual-vocabulary
[gebru]: https://doi.org/10.1145/3458723
[gelman-unwin]: https://doi.org/10.1080/10618600.2012.761137
[healy]: https://press.princeton.edu/books/paperback/9780691181622/data-visualization
[healy-moody]: https://doi.org/10.1146/annurev-soc-071312-145551
[heer-bostock]: https://doi.org/10.1145/1753326.1753357
[hehman-xie]: https://doi.org/10.1177/25152459211045334
[hullman]: https://doi.org/10.1109/TVCG.2011.255
[jelinski-wu]: https://doi.org/10.1007/BF02447512
[knaflic]: https://onlinelibrary.wiley.com/book/10.1002/9781119055259
[komplexe-bilder]: https://www.w3.org/WAI/tutorials/images/complex/
[molnar]: https://christophm.github.io/interpretable-ml-book/
[munzner]: https://doi.org/10.1109/TVCG.2009.111
[r4ds-kommunikation]: https://r4ds.hadley.nz/communication.html
[r4ds-eda]: https://r4ds.hadley.nz/EDA.html
[r4ds-whole-game]: https://r4ds.hadley.nz/whole-game.html
[robertson]: https://www.microsoft.com/en-us/research/publication/effectiveness-of-animation-in-trend-visualization/
[saito-rehmsmeier]: https://doi.org/10.1371/journal.pone.0118432
[segel-heer]: https://doi.org/10.1109/TVCG.2010.179
[sklearn-cv]: https://scikit-learn.org/stable/modules/cross_validation.html
[sklearn-fallstricke]: https://scikit-learn.org/stable/common_pitfalls.html#data-leakage
[sklearn-kalibrierung]: https://scikit-learn.org/stable/modules/calibration.html
[sklearn-metriken]: https://scikit-learn.org/stable/modules/model_evaluation.html
[tableau-vocabulary]: https://public.tableau.com/app/profile/andy.kriebel/viz/VisualVocabulary/VisualVocabulary
[wcag]: https://www.w3.org/TR/WCAG22/
[weissgerber]: https://doi.org/10.1371/journal.pbio.1002128
[wickham]: https://doi.org/10.1198/jcgs.2009.07098
[wilke]: https://clauswilke.com/dataviz/
[wilke-farbe]: https://clauswilke.com/dataviz/color-basics.html
[wilke-geodaten]: https://clauswilke.com/dataviz/geospatial-data.html
[wilke-proportionen]: https://clauswilke.com/dataviz/proportional-ink.html
[wilke-unsicherheit]: https://clauswilke.com/dataviz/visualizing-uncertainty.html
[wilke-verzeichnis]: https://clauswilke.com/dataviz/directory-of-visualizations.html
[wilson]: https://doi.org/10.1371/journal.pcbi.1005510
