# make.com Preise: Was kosten Core, Pro und Teams wirklich, wann lohnt die Jahreszahlung – und warum kostet ein leerer Trigger trotzdem Credits? (Alle Tarife, Credit-Regeln und zwei Beispielrechnungen)

Make kostet 0 $ im Free-Tarif mit 1.000 Credits pro Monat. Wer mehr Volumen braucht, zahlt bei jährlicher Zahlung ab 12 $ pro Monat für Core mit 10.000 Credits, 21 $ für Pro und 38 $ für Teams; Enterprise läuft über ein individuelles Angebot. Die Abrechnung hat einen Haken, den die Preisseite nur in der Fußnote erklärt: Ein Szenario, das alle 15 Minuten nach neuen Daten sucht, verbrennt 2.880 Credits im Monat, auch wenn nie etwas Neues ankommt. Deshalb steht im Folgenden, wie ein Credit tatsächlich entsteht, was die Jahreszahlung gegenüber der monatlichen bringt und warum für Deutschland andere Dollarzahlen auf der Preisseite stehen können als für die USA.

> **Schnellauswahl:** Für die meisten kleinen Teams und Selbstständigen reicht **Core mit 10.000 Credits bei jährlicher Zahlung**. Unbegrenzt viele aktive Szenarien, Takt bis auf die Minute, Make Code und 5 GB Datentransfer sind enthalten, und 10.000 Credits decken rund 3.300 Läufe eines Szenarios mit drei Modulen. Wer nur eine oder zwei kleine Automationen betreibt, bleibt beim Free-Tarif. 👉 [Alle Tarife und den Preis für dein Land auf der Make-Preisseite ansehen](https://www.make.com/en/pricing?pc=mation)

## Alle Tarife im Vergleich

Die Preise gelten für die 10.000-Credits-Stufe in US-Dollar, wie Make sie auf der Preisseite ausweist (Stand: Dezember 2026). Die Monatsspalte entspricht der Zahlung ohne Jahresvertrag.

| Tarif | Credits pro Monat | Wichtigste Unterschiede | Preis jährlich / monatlich | Preis ansehen |
| --- | --- | --- | --- | --- |
| **Free** | 1.000 | 2 aktive Szenarien, Prüfung höchstens alle 15 Minuten | 0 $ / 0 $ | [Free-Tarif ansehen](https://www.make.com/en/pricing?pc=mation) |
| **Core** | 10.000 | unbegrenzte Szenarien, Takt bis 1 Minute, Make Code, API | 12 $ / 16 $ | [Core-Preis prüfen](https://www.make.com/en/pricing?pc=mation) |
| **Pro** | 10.000 | zusätzlich priorisierte Ausführung, eigene Variablen, Volltextsuche im Protokoll, Jahreskontingent als Pool | 21 $ / 28 $ | [Pro-Preis prüfen](https://www.make.com/en/pricing?pc=mation) |
| **Teams** | 10.000 | zusätzlich Teamrollen, geteilte Vorlagen, höchste Ausführungspriorität | 38 $ / 51 $ | [Teams-Preis prüfen](https://www.make.com/en/pricing?pc=mation) |
| **Enterprise** | individuell | zusätzlich SSO, Audit-Logs, Überziehungsschutz, eigene Funktionen, 24/7-Support | individuell | [Enterprise-Konditionen anfragen](https://www.make.com/en/pricing?pc=mation) |

Nutzer sind in jedem Tarif unbegrenzt, auch im Free-Tarif. Wer ein drittes Teammitglied einlädt, muss dafür keinen Tarifwechsel bezahlen; Teams lohnt sich erst, wenn getrennte Rollen und geteilte Vorlagen gebraucht werden.

Bei den technischen Grenzen unterscheiden sich die Tarife deutlicher als beim Preis:

| Tarif | Kürzestes Intervall | Max. Laufzeit | Max. Dateigröße | Ausführungsprotokoll |
| --- | --- | --- | --- | --- |
| Free | 15 Minuten | 5 Minuten | 5 MB | 7 Tage |
| Core | 1 Minute | 40 Minuten | 100 MB | 30 Tage |
| Pro | 1 Minute | 40 Minuten | 250 MB | 30 Tage |
| Teams | 1 Minute | 40 Minuten | 500 MB | 30 Tage |
| Enterprise | 1 Minute | 40 Minuten | 1.000 MB | 60 Tage |

Dazu kommen API-Limits von 60 Aufrufen pro Minute bei Core, 120 bei Pro, 240 bei Teams und 1.000 bei Enterprise sowie 5 GB Datentransfer je 10.000 Credits (Free: 512 MB). Der Datentransfer skaliert automatisch mit dem gebuchten Volumen. Data Stores sind unabhängig vom Tarif auf 1.000 pro Organisation begrenzt, ein einzelner Store muss mindestens 1 MB groß sein.

Für Firmen mit weniger als 20 Mitarbeitenden gibt es zusätzlich einen Start-up-Plan mit 50 % Rabatt auf den Business-Tarif. Der Antrag läuft über die Make-Website und wird geprüft, ein Anspruch besteht nicht automatisch. Bezahlt wird per Kreditkarte, ACH-Lastschrift oder Google Pay, Enterprise auch auf Rechnung; NGOs und NPOs können Rabatt anfragen.

## Was kostet ein Credit?

Seit dem 27. August 2025 rechnet Make in Credits. Die früheren Operations wurden 1:1 umgerechnet, an der Rechnung selbst hat sich dadurch nichts verbessert.

| Vorgang | Credits |
| --- | --- |
| Trigger prüft auf neue Daten (auch wenn nichts gefunden wird) | 1 |
| Webhook, also Sofort-Trigger, pro eintreffendem Lauf | 1 |
| Modul-Aktion pro Datensatz (lesen, suchen, anlegen, ändern, umwandeln, aggregieren) | 1 |
| Router, Filter, Fehlerbehandlung, Aufruf eines Sub-Szenarios | 0 |
| Make Code | 2 pro Sekunde Laufzeit |
| Suche | 1, unabhängig von der Trefferzahl |
| KI-Modul mit eigenem OpenAI-, Claude- oder Gemini-Schlüssel | 1 plus Token beim Modellanbieter |
| KI über den Make AI Provider | 1 plus Token, in Credits umgerechnet |

Zwei Punkte daraus treffen fast jeden Neuling. Erstens fallen Credits pro Datensatz an, nicht pro Szenario-Lauf: Ein Trigger, der 10 Zeilen liefert und in ein Szenario mit zwei Aktionen führt, kostet 1 + 20 = 21 Credits, nicht 3. Ein Iterator über eine Tabelle mit 500 Zeilen multipliziert jedes folgende Modul mit 500.

Zweitens kostet die Prüfung selbst. Ein Szenario im 15-Minuten-Takt kommt auf 96 Prüfungen pro Tag und damit 2.880 Credits im Monat, egal ob etwas passiert. Im Stundentakt sind es 720, im Minutentakt 43.200. Wo die Quell-App einen Webhook anbietet, entfallen diese Kosten vollständig, und genau dort entscheidet sich, ob 10.000 Credits drei Wochen oder drei Monate reichen.

Als Orientierung für das Volumen: 10.000 Credits tragen etwa 5.000 Läufe eines Szenarios mit zwei Modulen, 3.333 Läufe mit drei Modulen, 2.000 mit fünf und 1.000 mit zehn Modulen, den Trigger jeweils eingerechnet. 👉 [Core-Tarif mit 10.000 Credits zum Jahrespreis ansehen](https://www.make.com/en/pricing?pc=mation)

## Zwei Beispielrechnungen aus der Praxis

Ein kleines Unternehmen mit fünf Szenarien, 750 Läufen pro Monat und je zwei Aktionen landet mit Sofort-Triggern bei 750 × 3 = **2.250 Credits**. Laufen alle fünf Szenarien dagegen im 15-Minuten-Takt, kommen 14.400 Prüfungen plus 1.500 Aktionen zusammen, also **15.900 Credits**.

| Szenario | Sofort-Trigger | Alle 15 Minuten prüfen |
| --- | --- | --- |
| Kleines Unternehmen, 750 Läufe, 2 Aktionen | 2.250 Credits | 15.900 Credits |
| Team von drei Personen, 5.000 Läufe, 3 Aktionen | 20.000 Credits | ca. 29.400 Credits |

Das ist der Unterschied zwischen einem 12-Dollar-Abo und einer Stufe, die den Regler nach oben zwingt. Beim Team von drei Personen mit 5.000 Läufen und drei Aktionen sind es mit Webhooks 20.000 Credits; wer alle fünf Szenarien pollen lässt, liegt bei rund 29.400.

Make veröffentlicht auf der Preisseite nur den 10.000er-Punkt, größere Stufen erscheinen erst, wenn man den Regler verstellt. Für 20.000 Credits kommt also ein Preis hinzu, den man sich auf der Seite selbst anzeigen lassen muss. Der Sprung ist meist kleiner, als man erwartet: Bei monatlicher Zahlung kostet der Wechsel von Core mit 10.000 auf Core mit 20.000 in Deutschland 12 $ mehr.

## Jahreszahlung, Extra-Credits und der Unterschied zwischen Aufstocken und Upgrade

Die Jahreszahlung bringt auf der US-Preisliste 25 %, also 16 $ auf 12 $ bei Core. Über zwölf Monate sind das 48 $ Ersparnis bei Core, 84 $ bei Pro und 156 $ bei Teams, jeweils auf der 10.000-Credits-Stufe.

Ein Detail, das in vielen Vergleichen fehlt: Bei Core werden die Credits auch im Jahresabo **monatlich zurückgesetzt**. Nur Pro und Teams bündeln das Jahreskontingent zu einem Pool, aus dem ein starker Monat schöpfen kann, ohne dass der schwache Monat vorher ungenutzt verfällt. Wer stark schwankende Volumina hat, kauft Pro also nicht wegen der Priorisierung, sondern wegen dieser einen Eigenschaft.

Wer mitten im Zyklus an die Grenze stößt, hat zwei Wege. Extra-Credits kosten seit dem 6. November 2025 **25 % mehr** als die Credits im Tarif, gekauft in 1.000er-Schritten oder automatisch in 10.000er-Paketen (Automatik nur bei Core, Pro und Teams, maximal bis zur Höhe des eigenen Tarifkontingents). Konkret bei Core mit 10.000 Credits in monatlicher Zahlung: ein einzelnes Extra-Credit kostet 0,002 $, ein automatisches Paket mit 10.000 Credits 20 $. Der Wechsel von 10.000 auf 20.000 Credits kostet dagegen nur 12 $ mehr. **Das Upgrade ist in diesem Fall günstiger als das Nachkaufen**, und zwar um 8 $ pro Monat.

Nicht verbrauchte Credits verfallen am Ende des Abrechnungszeitraums, auch die nachgekauften. Nur Enterprise hat einen Überziehungsschutz, der Szenarien über das Limit hinaus weiterlaufen lässt.

## Warum die Preise für Deutschland anders aussehen können

Make zeigt nicht allen Besuchern dieselbe Preistabelle. Es gibt drei Dollar-Listen: eine für die USA, eine für Westeuropa inklusive Kanada und Israel und eine für die übrigen Länder. Auf der US-Liste stehen bei jährlicher Zahlung 12 $, 21 $ und 38 $ für die 10.000-Credits-Stufe, auf der westeuropäischen 11 $, 20 $ und 36 $.

Für Deutschland passt das zu dem, was Makes eigene Länderabfrage ausliefert: bei jährlicher Zahlung und 10.000 Credits rund 1,10 $ pro 1.000 Credits, also etwa **11 $ pro Monat**; bei 300.000 Credits sinkt der Satz auf 0,63 $ pro 1.000. Die Preisseite selbst zeigt im regulären Seitenaufruf 12 $, was der US-Liste entspricht. Wenn du die Seite öffnest, siehst du die Tabelle für deinen Standort. Nimm diese Zahl als verbindlich, nicht die aus einem Vergleichsartikel, und schon gar nicht eine selbst umgerechnete Monatsvariante.

Zur Umsatzsteuer macht Make auf der Preisseite keine Angabe. Ob und in welcher Höhe deutsche Mehrwertsteuer aufschlägt, klärt sich im Bestellprozess.

## Wann Make nicht die günstigste Wahl ist

Die drei großen Anbieter rechnen in unterschiedlichen Einheiten, was jeden Preisvergleich ohne Umrechnung wertlos macht. Make zählt Credits pro Modul und Datensatz, Zapier zählt Tasks und stellt Polling-Prüfungen nicht in Rechnung, n8n Cloud rechnet pro Ausführung, unabhängig davon, wie viele Schritte darin stecken.

Für kurze, häufige Workflows mit Sofort-Triggern liegt Make vorn. Lange Ketten mit vielen Schleifen über Listen sind bei n8n günstiger, weil dort die Anzahl der Module im Lauf nichts ändert. Und wenn ein Szenario sehr oft prüft, aber fast nie etwas findet, kann Zapier den Vorsprung wieder aufholen, weil die Prüfung dort nichts kostet. Als Orientierung: Zapier Professional listet 10.000 Tasks mit rund 193,50 $ pro Monat, n8n Cloud Starter 2.500 Ausführungen mit 24 € pro Monat.

## Häufige Fragen

**Was passiert, wenn die Credits aufgebraucht sind?**
Szenarien hören auf zu laufen. Eintreffende Webhooks werden zwischengespeichert, 667 pro 10.000 lizenzierte Credits, maximal 10.000 Stück. Sobald wieder Credits da sind, laufen sie weiter; geplante Szenarien suchen dann ab dem letzten erfolgreichen Lauf nach Datensätzen, nicht ab dem Zeitpunkt des Ausfalls.

**Verfallen nicht genutzte Credits am Monatsende?**
Ja, auch nachgekaufte. Ein Übertrag in den nächsten Zyklus findet nicht statt. Wer regelmäßig knapp kalkuliert, verliert am Ende des Jahres mehr, als ein größerer Tarif gekostet hätte.

**Reicht der Free-Tarif für den Einstieg?**
Für eine oder zwei Automationen mit seltenen Läufen ja. Aber: 1.000 Credits sind bei einer Prüfung alle 15 Minuten nach etwa zehn Tagen aufgebraucht, weil die Prüfung selbst zählt. Der Free-Tarif erlaubt außerdem höchstens zwei aktive Szenarien und frühestens alle 15 Minuten einen Lauf.

**Muss ich Teams kaufen, wenn mein Team wächst?**
Nein. Nutzer sind in allen Tarifen unbegrenzt. Teams bringt Teamrollen, geteilte Vorlagen, 500 MB Dateigröße und die höchste Ausführungspriorität. Wer diese Rechte nicht braucht, fährt mit Pro günstiger.

**Kann ich kündigen und Geld zurückbekommen?**
Kündigen kannst du jederzeit, der bezahlte Zeitraum läuft bis zum Ende, danach wirst du auf Free zurückgesetzt. Nicht genutzte Credits wandern nicht in den Free-Tarif. Eine Erstattungsklausel steht auf der offiziellen Preisseite nicht; eine dritte Quelle schreibt, Abos seien nach der Bestellung nicht erstattbar. Wenn du das vor einem Jahresabo klären willst, frag vor dem Kauf beim Support nach.

## Welcher Tarif zu welchem Fall passt

Die Entscheidung hängt an zwei Zahlen: wie viele Credits du im Monat verbrauchst und ob dein Verbrauch schwankt.

- **Ein, zwei kleine Automationen, kaum Volumen** → Free. Alles darüber hinaus ist bezahlte Bequemlichkeit.
- **Regelbetrieb bis etwa 10.000 Credits, gleichmäßig verteilt** → Core mit jährlicher Zahlung. Unbegrenzte Szenarien und der Minutentakt sind hier drin, der Preis pro Credit ist der niedrigste der drei Einstiegstarife.
- **Stark schwankender Verbrauch oder Priorität zu Stoßzeiten** → Pro mit jährlicher Zahlung, weil nur dort das Jahreskontingent als ein Pool zur Verfügung steht.
- **Getrennte Rollen, geteilte Vorlagen, größere Dateien** → Teams. Nicht wegen der Nutzerzahl.
- **SSO, Audit-Logs, garantierter Weiterlauf über das Limit** → Enterprise.

Bevor du bestellst, prüf zwei Dinge. Erstens die Preistabelle, die deine eigene Session auf der Make-Seite anzeigt, denn die drei Länderlisten unterscheiden sich um bis zu 25 %. Zweitens, ob deine häufigsten Szenarien mit einem Webhook statt mit Polling laufen können; das ist der größte einzelne Hebel auf der Rechnung und entscheidet oft darüber, ob du eine Tarifstufe tiefer bleibst. 👉 [Aktuelle Make-Preise für deinen Standort prüfen](https://www.make.com/en/pricing?pc=mation)
