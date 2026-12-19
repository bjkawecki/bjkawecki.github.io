# Struktur und KM-System

Status: **Draft** / nächster Anschluss  
Zuletzt online: *Kontext als Ordnungsprinzip von Wissen*  
Der Kontext-Post kündigt an: Wie eine solche Struktur aussehen kann und wie sie sich in einem Wissensmanagement-System abbilden lässt.

Noch nicht entschieden, ob dieser Stoff und die Suchkosten-Notizen ein Artikel oder zwei werden.  
Verwandt: [`suchkosten-anforderungen-km-system.md`](suchkosten-anforderungen-km-system.md)

---

## Schon aufgenommen im Kontext-Post

- Dokumente haben Kontexte; Leser brauchen Einordnung.
- README als Beispiel für Name, Ort, Stand.
- Bei mehreren Quellen reichen einzelne Verweise nicht; Redundanz und isolierte Bestände.
- Gemeinsames Dokument als eine mögliche Lösung.

Die folgenden Notizen bleiben Rohstoff für den System-Artikel. Der README-Übergang ist die Brücke, nicht der ganze veröffentlichte Text.

## Brücke vom README-Beispiel

Dokumentation in der README eines Repositories bezieht sich auf Code. Was fehlt, ist Kontext: welches Produkt, welches System, welche Abläufe, welcher Kunde. Für ein Repository kann das noch in der README oder den Repo-Docs stehen. Bei fünf oder mehr Quellen braucht es eine Zusammenführung, die über die bloße Code-Beschreibung hinausgeht. Es läuft darauf hinaus, dass ein System unterschiedliche Wissensquellen zusammenhält und kontextualisiert.

## Kontexte organisieren

Solange ein Repository für sich steht, kann es seinen Kontext weitgehend selbst tragen. Mit wachsender Systemlandschaft funktioniert das nicht mehr.

Wenn jedes Repository seine Zugehörigkeiten und Beziehungen selbst beschreibt, entstehen Parallelität und Redundanz. Informationen werden mehrfach gepflegt, Zusammenhänge unterschiedlich dargestellt und Beschreibungen laufen auseinander.

Daraus folgt: Auch die Kontexte, in denen Dokumente stehen, müssen organisiert und verwaltet werden.

Ein zentrales System muss deshalb nicht sämtliche Dokumente selbst enthalten. Es muss die Kontexte und Beziehungen der verschiedenen Wissensquellen zusammenführen.

Das ist eine Grundlage, um DocsOps zu erklären.

Kontexte werden nicht erst geschaffen, sondern sind bereits vorhanden. Sie ergeben sich aus der Organisation, der Zugehörigkeit von Dokumenten, ihren Metadaten und ihren Beziehungen zu anderen Wissensquellen.

Kontextdimensionen, falls der Systemtext sie braucht:
- Metadaten: Was ist das für ein Dokument? Wer ist verantwortlich? Wie aktuell ist es?
- Zugehörigkeit: Zu welchem Produkt, System, Team oder Prozess gehört es?
- Beziehungen: Auf welche anderen Dokumente, Systeme oder Sachverhalte bezieht es sich?

## Anforderungen an ein solches System

| Anforderung | Bedeutung |
|---|---|
| Parallelität vermeiden | Zugehörigkeiten und Zusammenhänge sollen nicht an verschiedenen Stellen unabhängig voneinander definiert werden. |
| Eindeutigkeit herstellen | Dokumente, Zuständigkeiten und Beziehungen müssen eindeutig zugeordnet sein. |
| Wissensquellen verbinden | Das System soll unterschiedliche Quellen kontextualisieren, ohne sie zwangsläufig zu ersetzen. |
| Regeln durchsetzen | Die Anwendung soll durch ihre Struktur und Funktionsweise möglichst viel Ordnung bereits vorgeben, statt sie den Anwendern als zusätzliche Aufgabe zu überlassen. |

## Source of Truth für Wissensquellen

Das zentrale System soll nicht die einzige Source of Truth für Wissen sein, sondern eine Source of Truth für Wissensquellen.

Ein Unternehmen braucht nicht zwangsläufig ein einziges System, in dem sämtliches Wissen gespeichert wird. Unterschiedliche Informationen haben unterschiedliche Anforderungen und gehören deshalb möglicherweise in unterschiedliche Systeme. Was fehlt, ist eine zentrale Instanz, die verlässlich beschreibt, welche Wissensquellen existieren, wofür sie stehen und wie sie miteinander zusammenhängen.

Damit wird das zentrale System zur Ordnungsstruktur über den Wissensquellen.

Das ist eine Abgrenzung zu klassischen Dokumentationsplattformen und Wikis.

Begriffliche Notiz: „Source of Truth für Wissensquellen“ ist erklärungsbedürftig. Später vielleicht ein präziserer Begriff, etwa Source of Truth for Knowledge Architecture. Im deutschen Text die Unterscheidung zunächst behalten.

## Regeln durch das System

Ordnung soll nicht hauptsächlich durch Disziplin und Verhalten der Anwender entstehen, sondern durch das System selbst.

Nicht als möglichst starke Einschränkung formulieren, sondern als Gestaltungsprinzip:

Das System gibt die Struktur vor und lässt dort Freiheit, wo sie sinnvoll ist.

Unterschied: ein System, das Möglichkeiten zur Ordnung anbietet, und ein System, das Ordnung zu einem Bestandteil seiner Funktionsweise macht.

## Mögliche These

Mit wachsender Komplexität müssen auch die Kontexte organisiert werden, in denen Dokumente stehen.

Diese Erkenntnis entsteht aus dem README-Beispiel und führt zu den Anforderungen an DocsOps.
