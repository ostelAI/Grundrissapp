# Grundrissplaner

Grundriss-App fürs eigene Haus: Wände, Räume, Türen, Fenster und Einrichtung eintragen, Elemente miteinander verknüpfen und alles in 3D ansehen und begehen. Funktioniert am PC und am Handy.

**Online:** https://ostelai.github.io/Grundrissapp/

## Starten

- Am einfachsten über den Link oben.
- Am Handy lässt sich die App über das Menü (⋮) → *Als App installieren* auf den Home-Bildschirm legen. Am iPhone geht das in Safari über *Teilen → Zum Home-Bildschirm*.
- Nach dem ersten Öffnen läuft sie auch offline.

Lokal geht es auch, mit einem kleinen Server:

```bash
python -m http.server 8765
```

Danach http://localhost:8765 öffnen.

## Hauptmenü

Beim Öffnen erscheint das Hauptmenü mit allen deinen Projekten als Vorschaubild. Neue Projekte legst du so an:

- **Haus nach Maß**: Breite, Tiefe, Stockwerke, Außenwand, Keller und Dach angeben, dann stehen die Außenwände sofort. Breite und Tiefe sind Außenkanten, die Wände gehen nach innen.
- **Leeres Projekt**: Du zeichnest alles selbst.
- **Beispielhaus**: Ein fertiges Haus zum Ausprobieren.
- **Datei öffnen**: Ein gesichertes Projekt (`.json`) laden.

Über ⋮ an einem Projekt kannst du es umbenennen, duplizieren, sichern oder löschen. Mit dem Haus-Symbol oben links kommst du aus jedem Projekt zurück ins Menü.

## Bedienung

Verwandte Werkzeuge liegen in der Leiste hinter einem Knopf, der erst fragt, was man will: *Wand* (ziehen, trennen), *Öffnung* (Tür, Fenster, Durchgang, Dachfenster), *Objekt* (Objekt, Treppe, Schornstein), *Leitung* (Leitung, Rohr ↕, Schacht) und *Boden* (ausgleichen, Meterriss). Die Tasten schalten direkt.

| Werkzeug | Taste | Funktion |
|---|---|---|
| Auswahl | `V` | Anklicken/antippen & ziehen; leere Fläche ziehen = verschieben; Mausrad bzw. zwei Finger = Zoom |
| Wand | `W` | Punkte setzen. Für eine exakte Länge die Zahl tippen + Enter, oder oben Länge eingeben und Richtung (→ ↓ ← ↑) wählen |
| Raum | `R` | In einen umschlossenen Bereich klicken; der Raum wird erkannt (Alt+Klick = frei zeichnen) |
| Tür / Fenster / Durchgang | `T` / `F` / `G` | Auf eine Wand klicken |
| Objekt | `O` | Möbel, Küche, Bad, Elektro (Steckdose, Schalter, Lampe, Zählerschrank, Unterverteiler …), Treppe |
| Ausbau | `B` | Fußbodenaufbau und abgehängte Decke je Raum planen, mit Materialliste |
| Höhen | `I` | Geschosshöhen im ganzen Haus ansehen und eintragen, Höhe zwischen zwei Stellen ablesen |
| Meterriss | `H` | Höhenmarke 1,00 m über dem Fertigfußboden an die Wand setzen |
| Leitung | `P` | Wasser, Heizung, Abwasser, Strom, Netzwerk oder Lüftung zeichnen |
| Schacht | `C` | Versorgungsschacht durch alle Stockwerke setzen und belegen |
| Rohr ↕ | `U` | Fallrohr oder Steigleitung durch die Stockwerke setzen |
| Verknüpfen | `L` | Zwei Elemente anklicken, z. B. Schalter → Lampe; geht auch über Stockwerke hinweg |
| Messen | `M` | Zwei Punkte setzen. Die Bemaßung bleibt mit Maßzahl im Plan stehen. Alle Maßzahlen stehen nach DIN über der Maßlinie, lesbar von unten oder von rechts |

**Ausbau und Material:** Werkzeug „Ausbau“ wählen, Raum antippen.
- *Fußboden:* Vorlage wählen und Schichten anpassen (OSB, Schüttung, Dämmung, Tackerplatte, Heizrohr, Estrich, Parkett, Flüssigfußboden …). Die App rechnet Aufbauhöhe, Heizkreise und Rohrlängen und warnt, z. B. bei zu wenig Estrich über dem Rohr.
- *Decke:* Abhängung, Profile, Platten und Dämmung wählen. Die App legt Profile, Abhänger und Platten aus (Abstände nach Knauf D112 ohne Brandschutz) und vergleicht die Plattenformate.
- *Leitungen:* Medium, Größe und Verlegung (Boden, Wand, Decke) wählen, Anfang antippen, Ecken setzen, am Objekt aufhören. Zahl tippen und Enter = genaue Länge, Doppelklick oder Esc = Ende. Ändern mit „Auswahl“: Leitung antippen, dann Stück oder Ecke ziehen.
- *Schacht:* Größe wählen und in den Raum tippen. In der Seitenleiste die Leitungen festlegen; der Querschnitt zeigt, ob alles mit Dämmung und Muffen hineinpasst.
- *Materialliste:* für Raum, Stockwerk oder ganzes Haus. Reste aus einem Raum werden im nächsten verwendet. Paketgrößen lassen sich mit ✏️ ändern.
- *Schichten* (1.2.48): auch Rauspund (`rau`, Brettbreite `b`), Lagerhölzer (`lager`, Abstand `a`, Dämmung `ins`), Holzfaser (`hfd`, `hft`), Verlegespan (`span`), Dielen, Kork, XPS, Rieselschutz, Abdichtung. Reihenfolge und Dicken in `FL`, Gruppen in `FL_G`, Vorlagen in `FL_TPL`.
- *Im Bauablaufplan* (1.2.47) steht die Liste vom ganzen Haus im Reiter *Einkauf*, nach Gewerk und zum Abhaken. Technik: `matHouse` rechnet, `bauSendMat` schickt sie als `grundriss-material`, solange der Einkauf offen ist (`bau-material`). Die Zuordnung Bereich → Reiter steht in `MAT_TABS`.
- *Höhen:* 0 ist immer die Oberkante Fertigfußboden (OKFFB). Der Aufbau liegt darunter.
- *Höhen ab Meterriss* (1.2.49): im Raum oder im Stockwerk 4 bis 8 Punkte vom Meterriss bis zum Rohboden eintragen, dann *Aufbau vorschlagen*. Technik im Abschnitt *Meterriss*.
- *EPS-Granulat* (1.2.51) als Ausgleich: `epsf` Fertigmischung (ab 15 mm, 50-l-Sack), `epsm` zum Selbstmischen (ab 30 mm, 200-l-Sack und 1,5 Säcke Zement, `GRAN_Z`). Zementgebundene Arten stehen in `LEV_Z`, Mindest- und Höchstdicke in `LEV`, Liter und Sackgröße in `LEV_L`.
- Die Mengen sind Richtwerte. Statik, Brandschutz, Heizungsauslegung und Elektroanschluss macht der Fachbetrieb.

Weitere Tasten am PC:

| Taste | Funktion |
|---|---|
| `Entf` | Auswahl löschen |
| `Q` / `E` | Objekt drehen |
| `Strg+D` | Objekt duplizieren |
| `Strg+Z` / `Strg+Y` | Rückgängig / Wiederholen |
| `Strg+S` | Projekt als Datei sichern |

**Am Handy** ist der Grundriss zum Ansehen und Nachmessen da, gezeichnet wird am Rechner:
- Wand, Raum, Fenster, Objekt oder Leitung antippen: die Karte unten zeigt die Maße. Als Wand zählt nur der angetippte Abschnitt zwischen zwei Querwänden, nicht die ganze Hauslänge.
- **Raummaße eintragen** (1.2.39): blaue Zahl im Plan antippen und das gemessene lichte Maß eingeben. Geht auch in der Karte von Raum oder Wand und in der Wandansicht unten an der Länge. In kleinen Räumen zeigt der erste Tipp die Karte, der zweite öffnet das Maß. Das Außenmaß lässt sich am Handy nicht ändern.
- **Maße ändern:** in 3D auf Fenster, Tür oder Dose tippen, die Wand erscheint von vorne. Dann das unterstrichene Maß antippen und den neuen Wert eingeben. Dasselbe geht in der Karte, auch bei Möbeln. ↶ nimmt die Änderung zurück. Neu einzeichnen, verschieben mit dem Finger und löschen geht dort nicht.
- In der Wandansicht blättern ◀ ▶ zur nächsten Wand im Raum, außen zum nächsten Abschnitt. Zurück geht es mit ✕ oben oder in der Karte unten mit *Wandansicht schließen*, auch im Vollbild.
- 📏 misst zwischen zwei Punkten (wird nicht gespeichert), 👁 öffnet den Filter.
- Mit zwei Fingern zoomst und verschiebst du den Plan. Fotos und Notizen gehen auch am Handy.
- Doch am Handy zeichnen: Menü ⋮ → *Am Handy bearbeiten*. Dann ist die Werkzeugleiste unten wieder da. Tablets haben sie immer.

**Filter** (👁 oder rechts in der Leiste): blendet Objektarten, Leitungen, Bauteile, Maße und Beschriftung aus, in 2D, 3D und in der Wandansicht. Ausgeblendetes lässt sich nicht aus Versehen anklicken. Was du neu setzt, wird automatisch wieder eingeblendet. Der Filter gilt nur auf dem jeweiligen Gerät und ändert das Projekt nicht.

**Rechte Leiste:** Überschrift anklicken klappt einen Abschnitt auf oder zu, der Pfeil am Rand blendet die ganze Leiste aus.

**Zwischenebene** (1.2.40): Raum anklicken → *Bodenhöhe*, oder ＋ neben den Stockwerken → *Zwischenebene*. Stufenzahl und Stufenhöhe eingeben, der Raum liegt dann tiefer oder höher, z. B. der Vorraum zum Hauseingang.
- Die Stufen setzt die App auf Wunsch gleich vor die Tür zum Nachbarraum. Diese Tür sitzt auf dem oberen Boden, umstellbar an der Tür unter *Sitzt auf*.
- Haustür, Fenster und Objekte im Raum gehen mit. Brüstung und *Über Boden* zählen ab dem Boden dieses Raums, auch in der Wandansicht.
- Kellertreppe: im Keller unter den Raum setzen, sie endet von selbst auf der richtigen Höhe. *Führt hinauf zu* wählt ein anderes Ziel.

**Vorsatzwand** (1.2.46): Werkzeug *Ausbau* → *Wand*, Aufbau wählen und im Plan nahe an die Wand klicken. Geht auch über die Wand (*Wand davorsetzen*) oder den Raum (*Vor alle Wände setzen*).
- *Aufbauten*: Trockenbau weiß/grün, wedi, OSB, OSB mit Gipskarton, CD-Profile, direkt aufgeklebt, Vorwand mit Platz für Rohre. Schichten lassen sich ändern, ergänzen, umsortieren.
- *Schnittbild* zeigt Mauer, Abstand, Profil, Dämmung und Platten. *Schnitt in 3D* schneidet die Wand im Modell auf.
- *Größe*: von Ecke zu Ecke oder nur ein Stück, bis zur Decke oder mit eigener Höhe. Bei Dachschrägen folgt sie dem Dach.
- Objekte an der Mauer rücken davor, Rohre bleiben dahinter. Steht ein Rohr zu weit vor, kommt ein Hinweis.
- Blaue Raummaße gelten weiter von Mauer zu Mauer, das fertige Maß steht grün im Plan.

**Senkrechtes Rohr** (1.2.45): Werkzeug *Rohr ↕*. Oben Medium, Größe und die Stockwerke (von, bis) wählen, dann in den Plan klicken. Mit *Wand* oder *Ecke* rückt es von selbst an die Wand, der Abstand lässt sich als blaues Maß eingeben.
- *Anschließen*: mit *Leitung* vom Objekt bis zum Rohr ziehen. Es nimmt nur Leitungen vom selben Medium an, Leerrohre auch Kabel.
- *Unten* und *Oben*: durch den Boden, bis zum Anschluss, bis zur Decke, über Dach (Entlüftung) oder eigene Höhe.
- *Versatz*: je Stockwerk gerade hoch, versetzt unter der Decke oder versetzt im Fußboden. Danach das Rohr im oberen Stockwerk an seine Stelle ziehen, unten bleibt es stehen.
- *Gefälle*: Abwasser fällt zum Fallrohr, zum Schacht oder zur Leitung, in die es mündet. Der Pfeil zeigt die Fließrichtung. Leitung anklicken: cm je m ändern oder umdrehen.

**Objekte** (1.2.44): Werkzeug *Objekt*. Oben suchen (z. B. „Schrank“) oder einen Bereich aufklappen: Wohnen, Schränke & Regale, Schlafen & Kinder, Essen, Arbeiten, Flur & Deko, Küche, Bad, Waschen & Keller, Elektro & Licht, Heizung & Technik, Garten & Garage, Bau & Sonstiges. In allen Leisten ist immer nur ein Abschnitt offen.

**Verankern** (1.2.44): Objekt, Treppe oder Podest an einer Ecke oder Kante ziehen, bis es an einer Linie einrastet (Wand, Tür- oder Fensterkante, anderes Objekt). Die Seite wird grün und bleibt dort fest, die andere Ecke behält ihren Platz.
- Sind links und rechts fest, ergibt sich die Breite von selbst und ändert sich mit, wenn die Wand rückt.
- Rechts unter *Platz im Raum*: freie Seite antippen = bis zur nächsten Linie rücken und festhalten, grüne Seite antippen = lösen. Im Plan löst Wegziehen am Griff.
- Abstand zur Wand antippen: Wert eingeben und wählen, ob das Objekt rückt oder sich die Breite anpasst. Beim Ziehen Alt halten = ohne Einrasten.

**Wände anschließen** (1.2.44): Eine Wand kann überall auf einer anderen beginnen oder enden, sie wird verbunden und trennt den Raum ab. Lose Enden sind beim Zeichnen orange eingekreist. Ältere Pläne werden beim Öffnen am PC angeschlossen. Blaue Wand anklicken → *Wand hier festsetzen* übernimmt den jetzigen Abstand als festes Maß.

**Höhen** (1.2.43): Stockwerk oben anklicken (▾) → *Höhen: Rohbau, Boden, Decke*, oder rechts der Block *Höhen*. Drei Werte eingeben: *Rohbauhöhe* (Rohboden bis Rohdecke, bleibt fest), *Fußbodenaufbau*, *Decke abgehängt um*. Die *fertige Raumhöhe* rechnet sich daraus. Geht auch am Handy.
- Gilt für alle Räume im Stockwerk. Ein Raum mit anderem Boden oder anderer Decke: Raum anklicken, dort im Block *Höhen* eigene Werte eintragen, leer = wie im Stockwerk.
- Ändert sich etwas, rücken die Stockwerke darüber, Treppen und Deckenlampen mit. Der Keller wächst nach unten, das Erdgeschoss bleibt auf ±0,00.
- *Brüstung messen*: ab Rohboden (Fenster bleiben im Rohbau stehen, wenn der Boden dicker wird) oder ab fertigem Boden. Wird beim ersten Mal einmal gefragt.
- Fenster und Türen, die über die fertige Decke ragen, werden gemeldet.

**Schalter und Steckdosen** (1.2.43): Unter „Objekt“ → *Elektro & Licht* gibt es neben Steckdose und Lichtschalter auch *Schalter + Steckdose*, *Doppelwippe + Steckdose*, *Doppelwippe* und *Dimmer*, ebenso oben in der Wandansicht.
- Beim Setzen Anzahl im Rahmen und *Senkrecht* wählen. Senkrecht sitzt der oberste Schalter auf 1,05 m. Danach ist rechts jeder Platz im Rahmen einzeln wählbar.
- *Programm*: Gira E2 anthrazit (Vorgabe) oder weiß, gilt fürs ganze Haus.
- *Bestellliste*: zählt Rahmen, Einsätze, Wippen und Gerätedosen mit Gira-Nummern, für Raum, Stockwerk oder Haus.

**Zwischengeschoss** (1.2.42): Liegt ein Bereich mindestens 40 cm tiefer oder höher, steht er oben als eigener Reiter zwischen den Stockwerken. Anklicken zeigt nur diesen Bereich, der Rest ist blass (hineintippen = zurück). Noch ein Klick auf den Reiter: *Umbenennen*, *Höhe ändern*, *Bereich dazu zeichnen*, *Entfernen*.
- Anlegen über ＋ → *Zwischengeschoss*: mit einer Treppe nach unten, als Teil eines Raums (ohne Trennwand, zwei Ecken anklicken) oder als ganzer Raum.

**Treppe nach unten** (1.2.42): Werkzeug „Treppe“ → *Hinunter*, dann *ins Zwischengeschoss* oder *in den Keller* wählen und in den Raum klicken, von dem es hinuntergeht. `Q`/`E` dreht.
- Ins Zwischengeschoss: Stufen und Stufenhöhe eingeben und sagen, was unten liegt: der Teil davor (ohne Wand) oder der Raum hinter der Wand.
- In den Keller: Höhe und Loch im Boden kommen von selbst, auch vom Zwischengeschoss aus.
- *▼ runter* und *▲ hoch* im Plan zeigen die Richtung.

**Dosen in der Laibung** (1.2.42): Mit Steckdose, Schalter, Netzwerk- oder TV-Dose ins Fenster klicken (Plan oder Wandansicht), sie sitzt dann an der näheren Seite. Oder Fenster anklicken → *Dosen in der Laibung* → *Links*/*Rechts*. Geht auch in Durchgängen. Die Dose geht mit dem Fenster mit, die Laibung muss 8 cm tief sein.

**Zählerschrank und Unterverteiler** (1.2.40): Werkzeug „Objekt“ → *Elektro & Licht*. Größe rechts wählen, *Tür in 3D* öffnet den Schrank. Kabel lassen sich direkt anschließen. Die Größen sind gängige Richtwerte, die Auslegung macht der Elektriker.

**Leitungen im Bogen** (1.2.40): In der Leiste oben oder an der Leitung unter *Ecken* einen Radius wählen oder *frei geschwungen*. Freie Kurven formst du über die Punkte: dazwischen ziehen setzt einen neuen, Doppelklick entfernt ihn. Abwasser- und Lüftungsrohre bekommen weiter Formstücke.

**Aufziehen** (1.2.41): Treppe, Podest oder Objekt anklicken und an einer Ecke oder Kante ziehen. Die gegenüberliegende Seite bleibt stehen, an Wänden, Treppen und Podesten rastet es ein. Breite und Länge stehen am Objekt und lassen sich antippen und eingeben. `Alt` schaltet den Fang aus, `Shift` + Ecke verschiebt das ganze Objekt.
- Wände: anklicken und am Griff am Ende ziehen. Freie Enden werden länger oder kürzer und verbinden sich mit der nächsten Wand, Ecken zwischen Innenwänden gehen parallel mit.
- Was durch feste Maße bestimmt ist, bewegt sich nicht (z. B. die Außenwände). Dort das Maß antippen und ändern oder lösen.

**Zwischenpodest** (1.2.41): Treppe anklicken → *Zwischenpodest einfügen*, oder in der Leiste des Werkzeugs „Treppe“ → *Podest* und in die Ecke setzen. Danach rechts *Treppe vom Boden hinauf* und *Treppe weiter nach oben*.
- Die Treppen hängen an der Podestkante. Ziehen schiebt sie an der Kante entlang, auf eine andere Seite oder ganz weg. Wird das Podest verschoben oder aufgezogen, gehen sie mit.
- *Stufen darunter* legt die Podesthöhe fest. Bei ungleichen Stufenhöhen warnt die App, *Stufenhöhe angleichen* behebt es.
- Mehrere Podeste hintereinander gehen auch. Das Loch in der Decke gilt für die ganze Folge.
- Fertig in einem Stück: Form *Gerade mit Zwischenpodest*, *U-Form* oder *L-Form*, jeweils mit *Stufen bis Podest*.

**Treppenloch:** Im Stockwerk über der Treppe auf das Loch klicken (oder Treppe anklicken → *Kanten im Plan ziehen*). Kanten ziehen oder Maß anklicken. *Erste Stufen zudecken* lässt 2 m Kopfhöhe frei. Das *Treppenauge* der U-Form stellst du bei der Treppe ein.

**Stockwerke:** Das gewählte Stockwerk oben in der Leiste anklicken (▾) oder ein anderes mit der rechten Maustaste. Im Menü stehen *Umbenennen*, *Duplizieren*, *Höhen: Rohbau, Boden, Decke* und *Löschen*. Ein neues kommt über das + daneben: Dachgeschoss mit Dach, Stockwerk oben, Keller oder eine Kopie.
- *Keller* fragt nach Höhe, Wänden (nur Außenwände, alle oder leer) und Wandstärke. Die Außenmaße bleiben gleich, die Kellertreppe kommt auf Wunsch mit. Im Keller ist das Erdgeschoss blass zu sehen und seine Ecken fangen.
- *Duplizieren* legt die Kopie direkt darüber oder ganz nach oben, im Keller direkt darunter. Die anderen Stockwerke rücken passend, das Erdgeschoss bleibt auf 0,00. Fotos und Verknüpfungen werden nicht kopiert.
- *Löschen* schließt die Lücke. Liegt ein Anbau auf halber Höhe daneben, bleibt alles stehen. ↶ macht beides rückgängig.

**Jedes Element** kann Fotos (z. B. vom Sicherungskasten), eigene Angaben (Hersteller, Preis, Kaufdatum …) und Notizen bekommen. Angaben mit „Preis“ oder „Kosten“ im Namen werden in der Übersicht zu einer **Kostenübersicht** addiert. Über die **Suche** in der Übersicht findest du jedes Element in allen Stockwerken.

**Dach und Balkenlage:** + → *Dachgeschoss mit Dach*, oder im Menü ▾ des obersten Stockwerks *Dach aufsetzen*.
- Formen: Sattel-, Walm-, Krüppelwalm-, Mansard-, Zelt-, Pult- und Flachdach. Neigung, Kniestock (innen gemessen), Überstände und Eindeckung stehen rechts im Abschnitt *Dach*, mit Schnittzeichnung.
- Balkenlage: Pfetten-, Kehlbalken- oder Sparrendach, Querschnitte und Abstände, dazu die Holzbalkendecke darunter. Die Holzliste steht in der Materialliste.
- In 3D oben umschalten: *Dach zu*, *nur Balken*, *ohne Dach*. Im Plan lassen sich First, 1-m-/2-m-Linie und Sparren einblenden.
- *Dachfenster* (Taste D, nur mit Dach zu sehen): Dachfenster oder Gaube wählen, auf die Dachfläche klicken, Maße antippen. Auf dem Flachdach wird es eine Lichtkuppel.
- Gauben: Schlepp-, Satteldach-, Walm-, Flachdach-, Spitzgaube und Zwerchhaus. *Front zurück* 0 = bündig auf der Außenwand, dann ist das Fenster vorn ein normales Wandfenster.
- Passt ein Teil nach einer Änderung am Dach nicht mehr, bleibt es im Plan rot stehen und fehlt in 3D, bis es verschoben oder das Dach zurückgestellt ist.
- Wohnfläche unter der Schräge: unter 1 m zählt nichts, zwischen 1 und 2 m die Hälfte.
- Die Balken sind zum Planen. Was statisch nötig ist, rechnet der Zimmerer oder Statiker.

## 3D & Rundgang

- Die 3D-Ansicht zeigt alle Stockwerke. Mit *Schnitt* werden die Wände niedrig angezeigt, so siehst du von oben hinein.
- **Rundgang** startet die Ego-Perspektive. Am PC läufst du mit `WASD` und schaust mit der Maus. Am Handy läufst du mit dem Joystick links unten und schaust dich durch Wischen um. Treppen führen automatisch ins nächste Stockwerk.

## Speichern

- Alle Projekte werden automatisch auf dem jeweiligen Gerät gespeichert, im Browser.
- **Wichtig:** Sichere wichtige Projekte als Datei, über ⋮ → *Projekt sichern (.json)*. Die Datei enthält auch die Fotos. So überträgst du ein Projekt auch vom PC aufs Handy.
- Exportieren kannst du außerdem den Grundriss als Bild (`.png`) und das 3D-Modell (`.glb`, z. B. für Blender).

## Eingebettet im Bauablaufplan

Mit `?embed=bau` läuft die App als Reiter „Grundriss“ im Bauablaufplan (Repo `ostelAI/Bauablaufplan`).
Dann öffnet sie direkt das zuletzt benutzte Projekt, färbt Räume nach dem Fortschritt ihrer Aufgaben ein
und meldet angetippte Räume an den Bauablaufplan. Solange ein Projekt offen ist, blendet der Bauablaufplan seine
Reiterleiste unten aus; das Haus-Symbol führt ins Hauptmenü, dort ist sie wieder da. Die Nachrichten (`postMessage`) stehen im Skript unter
„Einbettung im Bauablaufplan“. Änderungen daran immer in beiden Repos machen.

## Planvorlage

Pro Stockwerk lässt sich ein Foto oder PDF des echten Grundrisses unterlegen (Seitenleiste → Stockwerk →
Planvorlage). Mit „Maßstab setzen“ (zwei Punkte + echte Länge) wird sie maßstäblich, danach zeichnet man die
Wände darauf nach. Daten: `floor.underlay = { photo, x, y, w, h, opacity, show }`, Bild im Store `photos`.

## Abgleich (Supabase)

Wer im Bauablaufplan/Haushaltsbuch angemeldet ist (gleiche Domain, gleiche Sitzung), dessen Projekte gleichen sich
zwischen Geräten ab: Tabellen `bau_grundriss` und `bau_grundriss_bilder` (SQL: Nachtrag 1.0.9 in `schema.sql` des
Bauablaufplans). Ohne Anmeldung bleibt alles auf dem Gerät. Code: Abschnitt „Abgleich über Supabase“ (`Sync`).

## Wandfotos in 3D

Ein Foto an einer Wand antippen → „In 3D auf …“ (eine Wandseite wählen). Gespeichert als `wall.views = { n, m }`
(Foto-ID je Seite, `n` = Seite in Normalenrichtung). Das Foto wird über die ganze Wandfläche gespannt;
Türen und Fenster bleiben frei. Sichtbar in 3D und im Rundgang.
Gerade ziehen: `wall.quads = { Foto-ID: [lo, ro, ru, lu] }` (Punkte 0…1 im Foto). Beim Aufbau der 3D-Szene
schneidet `rectifyImage` das Viereck per Homographie aus (max. 2048 px); das Originalfoto bleibt unverändert.

## Bemaßung (Bauzeichnung)

Einstellbar unter „Bemaßung“ (`settings.dimRoom`, `dimOuter`, `dimThick`, `showDims`):
- **Lichte Raummaße**: Länge jeder Raumkante (Räume liegen auf den Wandoberflächen); Rechtecke nur oben + links.
- **Außenmaße**: auf allen vier Seiten Maßkette der Öffnungen in den Außenwänden und Gesamtmaß (Begrenzungsrechteck).
- **Wandstärken** in cm in der Wand, **Wandlängen (Wandmitte)** = alte Achsmaße (seit 1.2.7 standardmäßig aus).
- Werkzeug „Messen“ fängt an Raumecken, Wandecken, Knoten und Wandoberflächen.
- **Maße ändern**: lichtes Maß, Gesamtmaß außen oder Wandstärke antippen → Wert eingeben. `moveWallLine` verschiebt die
  ganze gerade Wandflucht; angrenzende Öffnungen behalten ihre Lage, Räume (auto) passen sich an.
- **Eigene Maße** (`f.dims`): Messpunkte `a`, `b` fest, Maßlinie um `off` (m) versetzt, `mode` = `al` | `h` | `v`;
  Ziehen der Maßlinie ändert nur `off` (Hilfslinien bleiben an den Punkten), Punkte fangen per `snapMeasure`.
- **Nullpunkt** (`floor.origin`): im Werkzeug „Messen“ setzen; mit `settings.fromOrigin` beginnt jedes Maß dort
  (`dim.origin = true`, waagrecht/senkrecht je nach Richtung). Maß doppelt antippen oder „Maß ändern“ → `editUserDim`:
  Punkt a bleibt fest, am Punkt b rückt die Wandflucht parallel (`moveWallLine`) oder das ganze Haus (`moveHouse`,
  alle Stockwerke). Wandstärken nur noch an der ausgewählten Wand (`settings.dimThick` = überall).
- **Freie Räume hängen an Wänden** (`roomAnchors` / `applyRoomAnchors`): Ecken, die auf Wandflächen liegen, werden beim
  Wand-/Knotenziehen und bei `moveWallLine` wieder auf diese Flächen gesetzt. Raumecken fangen über `snapMeasure`
  (Wandecken, Innenecken an Wandstößen, Flächen). Wände: Kontur + 45°-Schraffur (`drawWallHatch`).
- **Raumformen wie in SolidWorks**: Werkzeug „Raum“ → Form wählen (`roomShape`) → zwei Punkte setzen (Ecke–Ecke,
  Kreis Mitte–Rand, `shapeFrom`) → Maße A/B bzw. Ø antippen (`editDim` type `shape`). `room.shape = {type,o,a,b}`,
  `o` bleibt beim Ändern fest, `shapePts` erzeugt die Punkte. Eckpunkt ziehen macht ein freies Polygon.
- **Fang-Einstellungen** (🧲 in der Zoomleiste): `settings.snapObj` (Ecken & Wände), `settings.snapGrid` + `grid`
  (Raster), `settings.ortho` (90°, auch für freie Raumpolygone über `orthoFrom`).- **Ablauf wie SolidWorks**: Wand → Form (`wallShape`: Rechteck, Quadrat, L-Form; `houseOutline`): zwei Außenecken,
  bei der L-Form als dritter Klick die Innenecke; Wandachse eine halbe Stärke innen (`insetPoly`). Das Raum-Werkzeug
  hat keine Formen mehr (nur Erkennen/frei zeichnen); ältere Formräume bleiben bearbeitbar. Innenwände wie gewohnt; `autoRooms` (in `changed()`) macht jede umschlossene Fläche zum Raum, geteilte
  Räume behalten Name/Farbe (Fläche unter der alten Raummitte). Abschaltbar über `settings.autoRooms = false`.
- **Parallel ziehen**: Wand ziehen = `moveWallLine` quer zur Wand; Ecke ziehen = `moveCornerParallel` (beide
  Wandfluchten rücken, `shiftNodes` hält Öffnungen); freie Raumecken halten waagrechte/senkrechte Nachbarkanten.
- **Wände fest** (`settings.wallsFixed`, Standard an, Schalter unter 🧲): Ziehen an Wand/Ecke verschiebt nur die Ansicht,
  Änderungen laufen über Maße. Ausgeschaltet gilt das parallele Ziehen von oben.
- Eigene Maße hängen wie freie Räume an den Wänden (`roomAnchors`). `guardedMove` macht eine Verschiebung rückgängig,
  wenn dabei Wände neu kollidieren (`wallConflicts`) oder eine Wand ihre Richtung umkehrt.

## Feste Maße (wie in SolidWorks)

- Ein eingegebenes Maß ist danach **fest**. Andere Änderungen können es nicht verändern. Zahl antippen → „🔓 Lösen“ gibt es frei.
- Farben: **Blau** = noch frei oder nicht nachgemessen, **Schwarz** = fest, **Grau** = ergibt sich aus festen Maßen. Freie Wände haben blaue Kanten.
- Außenmaß: Ist es fest, rücken bei Änderungen innen nur Innenwände. Bestehende Häuser gelten außen von Anfang an als fest.
  Neu gezeichnete Formen sind frei, bis die Außenmaße eingegeben sind; der Versatz einer L-Form braucht ein eigenes Maß.
- Mit festen Maßen verbundene Wände rücken gemeinsam. Geht eine Änderung nicht auf, wird sie abgelehnt und nichts geändert.
- Seitenleiste „Bemaßung“: zeigt, was noch frei ist; „Alles festlegen“ und „Innenmaße lösen“.
- Wandstärke: übliche Stärken oder eigenes Maß. Bei Außenwänden bleibt die Außenkante stehen, sie wachsen nach innen.
- **Wandstärke gleicht sich an** (1.2.38): Außenmaß und gemessenes lichtes Maß gelten beide, die Stärke ist nur ungefähr (Putz). Hat ein Maß kein freies
  Ende mehr, werden die Wände dicker oder dünner, wahlweise alle oder nur eine. „Stärke ist gemessen“ (`w.tfix`) nimmt eine Wand davon aus.

Technik: `floor.fix = [{ a, sa, b, sb }]` (Wand + Seite), `floor.def = { h, v, all }` (Außenmaß Breite/Tiefe, ganzer Umriss); Logik ab `sketch()`.
`fitPlan` löst je Richtung die Lagen aller Wandflächen (`faceModel`: kleinste Quadrate, feste Maße als Bedingung), `applyFaces` setzt sie um.
Wand: `tn` = eingegebene Stärke, `thickness` = angeglichene, `off` = Mitte des Mauerwerks neben der Achse (nur wenn Abschnitte einer Wand verschieden dick sind).
`wallFrame` liefert die Mitte des Mauerwerks, `wallAxis` die Achse durch die Knoten. `fix.v` = eingegebener Wert, `tidyFixes` räumt nach Teilen und Verschmelzen auf.

## Wände als ein Stück

Anstoßende Wände teilen die durchlaufende intern in Teilstücke (für die Raumerkennung). Bedient wird immer die ganze gerade Wand:
`wallRun(f, w)` liefert alle Teilstücke gleicher Stärke (auswählen, Länge, Höhe, löschen). `healWalls` fügt Teilstücke wieder
zusammen, sobald nichts mehr anstößt (nicht bei Wandfotos oder Notizen). Einzelnes Stück: „✂ Nur dieses Teilstück löschen“.
Fällt eine Trennwand weg, verschmelzen die Räume; benannte Räume behalten ihren Namen. Achspunkte und Achsmaße gibt es nicht mehr.

## Wände trennen

Werkzeug „Trennen“ (X), Funktionen `cut…`: **Stück herausschneiden** (zwei Punkte oder Anfang + Länge), **bis zur nächsten Wand**, **nur trennen**.
`cutPoint` rastet an Wandenden, anstoßenden Wänden und Öffnungskanten ein und liegt nie in einer Öffnung. „Nur trennen“ setzt am Knoten
`cut = true`; `wallRun` und `healWalls` fügen dort nicht zusammen, im Plan steht ein Trennstrich. „Wieder verbinden“ löscht `cut`.

## Wandansicht

Wand in 3D antippen oder in den Eigenschaften der Wand die Seite wählen. `elev` hält Punkt und Blickrichtung (`p`, `nrm`), `elevGeom()` ermittelt
daraus bei jedem Zeichnen Wand, Raum und sichtbaren Bereich. Koordinaten: X ab linkem Wandende aus Sicht des Betrachters, Z über Boden.
- Setzen (`elevPlace`): Dosen, Schalter (1- bis 5-fach im Rahmen, `gang`/`vert`), Türen, Fenster, Durchgänge, alle Wandobjekte. `ELEV_STD` = übliche Höhen.
- Maße antippen (`elevEdit`): der Abstand zur Raumecke wird als fester `hold` gespeichert, alles andere ist einmalig.
- Leitungszonen (`elevZones`) sind eine Orientierung nach DIN 18015-3, kein Ersatz für die Planung durch den Elektriker.

## Lage von Fenstern und Türen

`o.hold = { r, k, dir, v, free }`: Abstand `v` vom Bezug `r` bis zum Messpunkt `k` der Öffnung (Kante −1/1, Mitte 0). Bezug = Wandfläche `{ w, s, q }`,
andere Öffnung `{ o, k }` oder freies Wandende `{ n }`. Eingeben = fest, `free` = nur gemessen.
- `syncOpenings()` stellt feste Abstände nach jeder Änderung wieder her (Bezugsöffnungen zuerst) und warnt, wenn einer nicht mehr passt (rot im Plan).
- `openRefs` = alle Bezüge auf der Wandflucht, `refAt` = Bezug unter dem Zeiger (Werkzeug `opref`), `openGapDlg` = Dialog für Plan, Maßkette, eigene Maße und Wandansicht.
- Eigene Maße an einer Fensterkante merken ihre Bezüge in `d.op` und gehen mit.
- Querwände: `clearEnds` hält neue und verschobene Öffnungen daneben. `openCan` nennt die möglichen Abstände, `openStuck` und `openTwin` finden Öffnungen in der Querwand oder doppelt an einer Stelle.

## Objekte und 3D

`LIB` = Auswahl (`as`/`set`: Variante eines anderen Typs), `OBJ` = 3D-Form je Typ, `OBJ_OPTS` = Auswahlfelder in den Eigenschaften. Rückseite = −d/2.
`autoMir` spiegelt Duschglas und Ecksofa passend zur Wand. `upperCabs`: Oberschränke nur ohne Fenster dahinter, außer selbst gewählt (`ober`).
**3D-Steuerung** (`nav`): WASD/Pfeile schieben, Q/E bzw. Bild↑/↓ senkrecht, Umschalt = schneller; aktiv in „3D“ oder mit dem Zeiger über dem 3D-Fenster.

## Schornsteine

Werkzeug „Schornstein“ (K): einzügig, mit Lüftungsschacht oder zweizügig, Zug rund oder eckig, eigene Maße. Platzwahl Ecke/Wand/Frei wie bei allen Objekten.
- `type: 'schornstein'`, ein Exemplar je Stockwerk mit gemeinsamer `cid`; `syncChimneys` gleicht Lage und Maße ab.
- Abstände zur Wand antippen = fest (`hold`), er rückt dann mit der Wand mit. „Steht in“ wählt die Stockwerke.
- 3D (`chimneyMesh`): durch alle Decken, oben `over` Meter über die letzte Decke. Grundfläche wird vom Raum abgezogen (`roomArea`).

## Platz im Raum (alle Objekte)

Vor dem Setzen und in den Eigenschaften wählbar: `place` = `corner` (nächste Raumecke), `wall` (nächste Wand, Rücken zur Wand) oder `free`.
`placeItem` setzt und dreht das Objekt, `autoHold` merkt sich anliegende Wände in `hold` (`auto: true`), `syncChimneys` hält es beim
Verschieben der Wand dort. Eingetippte Abstände sind feste `hold`-Einträge ohne `auto`. Voreinstellung je Objekt: `PLACE_DEF`.

## Aufziehen (Technik)

`itemGrips`/`gripAt` liefern die Griffe (`GRIPS`: Ecken 0–3, Kanten 4–7), `dragSize` zieht mit Fang, `sizeItem` hält die Gegenseite fest.
Seiten mit festem Abstand (`hold` ohne `auto`) sind gesperrt, Objekte in Ecke/an der Wand gehen nicht in die Wand hinein.
Wände: `wallEnds` kennt die Enden (frei, Ecke, T-Stoß, durchlaufend), `pullStart`/`pullWall` ziehen. Ecken laufen über `moveGroup`, bestimmte Wände bleiben.

## Podeste

Objekt `type: 'podest'` (`h` = Oberkante über dem Boden, `build`, `rail`). Eine Treppe zeigt mit `nach` auf das Podest, an dem sie ankommt, und mit
`von` auf das, an dem sie beginnt; `z` und `h` rechnet `syncDocks` daraus. `it.an` = `{ id, k, side, t }` hält die Lage an der Podestkante,
`dockRoot` macht ein anderes Teil der Folge zum Halter (z. B. beim Ziehen). `stairsInto` liefert die ganze Folge für das Deckenloch, `stairsTo` nur die Treppen, die oben ankommen.

## Treppenarten

Form (`stair`): gerade, gerade mit Podest (`sland`, Podestlänge `landL`), U-/L-Form mit Podest (`uland`, `lland`; `landN` = Stufen bis zum Podest), viertel-/halbgewendelt, Spindeltreppe (`spiral`).
Bauart (`build`): `beton`, `massiv`, `stahl` (Stahlwangen), `holz` (Holzwangen), `holm` (Mittelholm), `krag` (nur an der Wand befestigt).
Dazu Setzstufen (`riser`) und Geländer (`rail`; `railAuto` wählt die freie Seite). 3D: `stairMesh`. Treppen ohne `build` sind über ein ganzes Stockwerk `beton` (unten offen), sonst `massiv` (`stairBuildOf`); alte massive Treppen stellt `normalize` einmal um (`settings.stairV2`).

## Vorsatzwand (Technik)

Objekt `type: 'vorsatz'`. `lay` = Schichten von der Mauer zum Raum `[{ k, d (mm), ins, f, n }]`, `sp` = Ständerabstand, `on: { w, s }` = Wand und Seite, `vr` = `full` | 0 | 1 (ab linker/rechter Ecke) mit `vo` und `vl`, `hh` = eigene Höhe. Lage, Länge, Dicke und Höhe rechnet `syncVor` nach jeder Änderung neu.
`vorDepth` rückt Objekte davor (`fixItem`, `chimGaps`, `snapLines`, `placeItem`), `vorHoles` liefert Fenster und Türen, `vorTop` die Oberkante unter dem Dach. `vorSvg` = Schnittbild, `vorMesh` = 3D, `matVor` = Materialliste. Vorlagen stehen in `VOR_TPL`, Schichten in `VL`.
Leitungen im Fußboden: `runZ` begrenzt die Höhe auf unter dem Boden, `xray` zeigt gewählte Leitungen durch, `glassFloor` macht den Boden durchsichtig.

## Senkrechtes Rohr und Gefälle (Technik)

Objekt `type: 'strang'`, ein Exemplar je Stockwerk mit gemeinsamer `cid` (wie Schornstein und Schacht). `m`, `s` = Medium und Größe, `zu`/`zo` = unteres und oberes Ende (Zahl, `boden`, `decke`, `dach`, leer = von selbst), `over` = Höhe über Dach. `vs` + `vl` (`decke` oder `boden`) markiert einen Versatz ab diesem Stockwerk, `riserGroup` ist das Stück genau übereinander.
`syncRisers` gleicht die Exemplare ab, `riserEnds` und `riserPath` liefern den Verlauf für Plan, 3D, Wandansicht und Materialliste.
Gefälle: `fallOf(f, p)` rechnet die Höhe entlang der Leitung ab dem tiefen Ende. `p.sl` = cm je m, `p.flow` = umgedreht.

## Verankern und Wandanschluss (Technik)

`it.hold` hält je Richtung eine Seite an einer Wand, `it.anc` weitere Seiten (`h-1`, `h1`, `v-1`, `v1`) an Wandfläche, Wandende, Öffnung, Objekt oder Raumrand (`ancPos`). `fixItem` rechnet Lage und Größe daraus, `syncChimneys` ruft es nach jeder Änderung auf, mehrfach, weil Objekte aneinander hängen können. `leansOn` verhindert Kreise. `snapLines`/`bestLine` sind der Fang, `setSides` merkt sich die Treffer nach dem Ziehen.
`dropStubs` entfernt Wandreste, die ganz im Mauerwerk einer anderen Wand stecken (unsichtbar, teilen aber die Wand), beim Öffnen und nach jeder Änderung.
`joinEnds` führt Wandenden, die im Mauerwerk oder höchstens 2 cm vor einer anderen Wand enden, bis zu deren Achse und verbindet sie. Knoten mit `cut` bleiben getrennt.
Vorschaubilder der Objekte entstehen beim Aufklappen aus den 3D-Modellen (`thumbShot`) und werden nicht gespeichert.

## Höhen (Technik)

`f.height` = Rohdecke über dem fertigen Boden, `okffb(f)` = Fußbodenaufbau, `rawH(f)` = beides zusammen = Rohbauhöhe. `f.abh` = Decke abgehängt um; am Raum `r.roh`, `r.fbh`, `r.abh`.
`roomH(f, r)` ist die fertige Raumhöhe, `ceilZ` die Unterkante der Decke. `syncHeights` hält die Rohbauhöhe fest, wenn sich der Aufbau ändert (`f.fbA` = zuletzt eingerechneter Aufbau), `setRaw` ändert sie.
`settings.zRef` = `roh`/`ffb`: worauf sich Brüstungen beziehen. `slabLike` und `stairFix` halten beim Duplizieren und Löschen von Stockwerken Decken und Treppen passend.

## Checkliste „Was fehlt noch?“ (Technik)

- `chkItems(f)` rechnet die Punkte eines Stockwerks bei jeder Anzeige neu aus den Daten, `chkStat()` den Stand je Stockwerk (gemerkt je `lastState`), `chkDlg()` zeigt die Liste, `chkCard()` die Karte oben in der Leiste.
- Gespeichert wird nur, was sich nicht ablesen lässt: `f.chk` / `r.chk` = `{ Punkt: 1 }` (Wert bestätigt oder „nicht nötig“) und `o.chk` bei Fenstern und Türen. `chkSet` setzt und löscht. `dupFloor` nimmt `f.chk` nicht mit.
- Eine Zahl gilt als offen, solange sie noch der Vorgabe entspricht (Rohbauhöhe 2,40/2,50/2,60 m, Decke 25 cm, Fenster und Türen in `CHK_STD`). `setRoh` und das Feld „Deckenstärke“ setzen den Haken auch dann, wenn genau die Vorgabe eingetragen wird.
- Neuer Punkt je Raum: Eintrag in `CHK_ROOM` und `room('…')` in `chkItems`.
- Im Bauablaufplan: `bauSendChk` schickt `grundriss-check` mit allen Punkten je Stockwerk (`items: [{ k, t, ok, sub }]`) oder `{ none }`, `bau-check { fid, k }` öffnet die Liste bei diesem Punkt. Kommt der Sprung vor dem Start an, wartet er in `chkWait`, `enterProject` holt ihn mit `chkGo` nach.

## Meterriss (Technik)

Der Meterriss liegt 1,00 m über dem fertigen Boden. `f.mr = { n, up, x, y }` = Fixpunkt (Name, Höhe des Meterrisses darüber, Lage im Plan), `r.mp = [{ v, x?, y? }]` = Messpunkte in mm vom Meterriss bis zum Rohboden, ohne `x`/`y` an der Standardstelle (`mpSpots`).

Leiste links (seit 1.2.56): `BAR` legt Reihenfolge und Gruppen fest, `renderTools` zeichnet sie, `toggleToolMenu` öffnet die Abfrage. `TOOLS` bleibt die Liste aller Werkzeuge mit Taste und Hinweis.

Seite „Höhen“ (seit 1.2.56): Werkzeug `height`, am Handy über die Karte (`heightCard`) oder das Menü ⋮. `houseSvg` zeichnet den Schnitt, `heightAsk`/`hzSet` nehmen Eingaben an, `storeyDlg` ändert die Geschosshöhe (Rohbauhöhe oder Decke rechnet mit), `spanBox` misst zwischen zwei Stellen. Gerechnet wird mit den vorhandenen Werten (`setRoh`, `setSlab`, `setFfb`, `setAbh`), neu gespeichert wird nichts.

Seite „Boden“ (seit 1.2.53): Werkzeug `level` in der Leiste links, am Handy über die Karte (`levelCard`) oder das Menü ⋮. `renderLevel` zeichnet Fixpunkt, Aufbau und je Raum Punkte, Schichten und Bedarf, `lvlRoom` rechnet, `levelTap` = Antippen im Plan, `levelApply` übernimmt den Aufbau. `oldGot`/`oldBox`: Werte aus dem früheren Reiter „Boden“ im Bauablaufplan (`bau-altwerte`, Antwort `grundriss-altwerte`). `settings.mrPlan` = Wahl für den Vorschlag (Rohboden, Ausgleich, Dämmrolle, Estrich), `r.mpCov` = Belag, solange noch kein Aufbau im Raum steht.
`mpCalc` liefert höchste, tiefste und mittlere Stelle (nach Abstand gewichtet). Die Schicht mit `auto: 1` (`lam`, `gsch`, `schutt`) gleicht aus: `mpLev` rechnet ihre Dicke, `syncLev` schreibt die mittlere Dicke nach `l.d`. `planFor`/`planDlg` = Vorschlag.
Beim Duplizieren eines Stockwerks bleiben Messpunkte und Fixpunkt beim Original.

## Schalterprogramm (Technik)

`it.ins` = Einsatz je Platz im Rahmen (`dose`, `wippe`, `serie`, `dimmer`, `netz`, `tv`), von links bzw. oben; fehlt die Liste, gilt die Objektart (`insOf`). `INS` enthält Namen und Artikelnummern, `SWP` die Programme,
`settings.swp` die Wahl. `gangInit` baut neue Rahmen, `insSet` hält Objektart und Name passend, `matSwitch` zählt für die Materialliste.

## Zwischengeschoss und Treppe nach unten (Technik)

`it.ab` = Bodenhöhe am Fuß einer Treppe, die im selben Stockwerk hinunterführt (`isDown`). `pits` leitet daraus die tiefe Grundfläche unter der Treppe ab,
`footZone` findet, was unten anschließt, `syncDown` gleicht Höhe und die Fläche davor ab. Räume mit `sub` liegen in einem anderen Raum (ohne eigene Wände),
mit `st` folgen sie der Treppe. `levelsOf`/`allLevels` liefern die Reiter, `zg` ist der gewählte. Kellertreppen stehen im Stockwerk darunter (`downItem` mit Ziel `kg`).

## Dosen in der Laibung (Technik)

`it.lb` = `{ o, s, k, q }`: Öffnung, Seite entlang der Wand, Raumseite, Abstand Raumkante bis Mitte. `lbSet` rechnet Lage und Drehung aus dem Fenster, `syncLb` hält sie nach und löscht sie mit dem Fenster.

## Dach (Technik)

`f.roof` = `{ type, rot, pitch, pitch2, knick, hip, knee, flat, over, overG, cover, cons, sp, re, pf, mid, post, kb, zg }`, `f.joist` = `{ dir, sz, e, open }`
(Holzbalkendecke unter diesem Stockwerk). Jede Dachfläche ist eine Ebene z = a·x + b·y + c (Unterkante Sparren) in einem mitgedrehten
Raster; `ringRects` zerlegt L- und T-Häuser in Rechtecke, das höhere Dach gewinnt, so entstehen Grate und Kehlen von selbst.
`roofGeo` liefert die Flächen, `roofTimber`/`joistTimber` die Hölzer samt Liste, `roof3D`/`joist3D` die Körper, `roofWallTop` die Oberkante
der Wände, `headRoom` die Kopfhöhe im Rundgang, `livingArea` die Wohnfläche. Nicht rechtwinklige Häuser bekommen ein Rechteckdach mit Hinweis.

`f.roof.add` = Dachfenster `{ id, t: 'win', w, h, u, x, y }` und Gauben `{ id, t: 'gaube', form, w, d, he, p, ww, wh, ws, clad, cutE, x, y }`, dazu `fx`/`fu` (feste Maße),
`sd` (Himmelsrichtung der Dachseite) und `fl`/`sc` (bündig, letzte Lage). `addGeo` rechnet die Lage auf der Fläche, `addCheck`/`addNear` prüfen, ob es passt (`bad`).
`roofFaces` schneidet die Dachflächen aus und hängt die Gaubenflächen an, `roofAt` kennt beide, deshalb stimmen Wände, Kopfhöhe und Wohnfläche von selbst.
Bei bündigen Gauben legt `syncDorms` ein Wandfenster mit `o.dorm` an und führt es mit. `dormTimber` wechselt Sparren aus und ergänzt die Gaubenhölzer.

## Treppen

Objekt `type: 'treppe'` mit `stair` (`straight` | `quarter` | `half`), `turn` (`r` | `l`), `sw` (Laufbreite) und `steps`
(leer = automatisch, höchstens 18,5 cm Steigung). `stairPath(it)` liefert Lauflinie, Schnittlinien, Grundflächen und
Fortschritt; 2D (`drawStair`), 3D (`itemMesh`), Treffer und Rundgang (`stairProgress`) nutzen alle dieselbe Geometrie.
Wendelstufen laufen auf die Innenecke zu (nicht verzogen). Platz im Raum über `placeItem` (Ecke, Wand, Frei).
**Treppenloch**: `stairsInto(f)` findet Treppen des Stockwerks darunter, die auf Höhe von `f` enden (`it.hole = false` schaltet
ab). Form `it.holeForm` (`rect` = Vorgabe samt Treppenauge, `stair` = L-Form; Spindel rund), Kanten `it.holeOff` (`l r t b xi yi o`
in m, plus = größer, in Treppenkoordinaten). `holeBox` rechnet die Kanten aus, `stairHole` liefert konvexe Stücke für `roomShapes`
(Bodenplatte und Zimmerdecke), `holeOutline`/`holeEdges`/`holeDims` den Plan. Auswahl-Art `hole` gibt es nur im Stockwerk mit dem Loch.
`holeHead` = kleinste Kopfhöhe unter dem Boden über der Treppe, `coverSteps` = „Erste Stufen zudecken“ (`HEAD` = 2 m).
**Treppenhaus**: `overHole(it)` = darunter kommt eine Treppe an, dann ist auch die Bauart `massiv` unten offen. Der Rundgang nimmt mit
`walkSurfaces`/`standOn` die höchste Fläche, die von der jetzigen Fußhöhe (`walk.foot`) erreichbar ist.
Die Raumfläche in m² bleibt unverändert (Loch wird nicht abgezogen).

**Automatische Maße verschieben**: `dimLine(..., { mv: { store, key, sg } })`; der Abstand (m) liegt in `room.dimOff` bzw.
`floor.dimOff` (`o0–3` Gesamtmaße, `c0–3` Maßketten, `h`/`v`/`k<i>` Raumkanten). Ohne Eintrag gilt der Standardabstand.
**Automatische Maße löschen**: `tapDim` → `hideDim` setzt `dimHide[key]` am Raum bzw. Stockwerk (gleiche Schlüssel wie `dimOff`;
einzelne Kettenabschnitte `c<Seite>:<Öffnungskante>><Öffnungskante>`). Zurückholen löscht `dimHide`.
