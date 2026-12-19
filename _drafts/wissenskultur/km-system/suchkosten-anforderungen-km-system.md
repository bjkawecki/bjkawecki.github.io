# Suchkosten und Anforderungen an ein KM-System

Status: **Draft** / Argumente, nicht ausformuliert  
Zuletzt online: *Kontext als Ordnungsprinzip von Wissen*  
Suchkosten sind im Schmiermittel-Post angelegt. Der Kontext-Post kann später quer verlinken (Silos, Redundanz, Source of Truth).  
Noch nicht entschieden, ob dieser Stoff und [`km-system-struktur.md`](km-system-struktur.md) ein Artikel oder zwei werden.

---

## Anschluss

- Schmiermittel-Post: Reibung im Wissensmanagement; Kosten vor allem **Suchkosten**; Gegenmittel **Transparenz** (welches Wissen existiert, wo es liegt, wer zugreifen darf).
- Kontext-Post: Wissen braucht Zusammenhänge; als Nächstes ist die Struktur und ihre Abbildung in einem KM-System angekündigt.
- Offen geblieben: *Wie* senkt ein System diese Kosten? Gatekeeping und Transparenz nicht wiederholen.
- Brücke: Transparenz und Kontext allein senken die Suchkosten noch nicht. Ein KM-System muss sie senken. Senkt es sie nicht oder erhöht es sie durch seine Beschaffenheit, läuft es seinem Zweck entgegen.

## These

- Suchkosten senken ist die **Nr.-1-Anforderung** an ein KM-System.
- Tendenz am Markt: KM-Software „endlos“ erweitern; jeden Bereich mit Wissensaustausch integrieren (Chat, Tickets, Intranet, Projekte …).
- Gegenthese: Ein KM-Programm soll **eine Sache sehr gut** können, nicht alles ein bisschen.
- Feature-Aufblähung erzeugt neue Orte, unklaren Zweck, neue Suchkosten – also genau die Reibung, die KM abbauen soll.

## Was Suchkosten hier meint

- Nicht: Wissen fehlt.
- Sondern: Wissen ist da, aber schwer greifbar (unbekanntes Dokument, unklarer Ort, fehlende Berechtigung ohne klaren Ansprechpartner, nur im Kopf eines Kollegen).
- Kosten: Zeit fürs Suchen und Nachfragen; mentale Last, weil unklar bleibt, wo etwas liegt oder wen man fragen muss.
- **Suchen** = Handlung (gezielt, nicht nur browsen).
- **Finden** = Ergebnis (Treffer mit Kontext und Zuständigkeit). Viele Tools können suchen, aber nicht zuverlässig finden.

## Anforderungen (aus Suchkosten abgeleitet)

1. **Wissen suchen können** – gezielte Suche, nicht nur Navigation durch wachsende Menüs.
2. **Wissen finden können** – Treffer, Einordnung, wer zuständig ist, ob Zugriff besteht oder wer ihn autorisiert.
3. **Wissen festhalten können** – im vorgesehenen Format des Systems, so dass es später wieder such- und findbar bleibt.
4. **Auf externes Wissen verweisen können** – wenn Wissen bewusst nicht ins KM integriert werden soll.

Nicht-Ziel / Abgrenzung:
- Integration anderer Werkzeuge ist nicht per se schlecht. Chat, Tickets, Code dürfen in ihren Systemen bleiben.
- KM muss nicht alles speichern. Es muss Quellen finden und einordnen können.
- Die „eine Sache“ hier: **finden und einordnen** (was existiert, wo es liegt, wozu es gehört, wer zuständig ist).

## Prüffrage für Features

- Hilft das Feature, Wissen **leichter auffindbar** zu machen oder **besser zu organisieren**?
- Wenn nein: gehört es nicht ins KM, auch wenn es „auch mit Wissen zu tun hat“.
- Zusatzfrage: Erhöht das Feature Suchkosten (neuer Ort, neues Format, unklare Zuständigkeit, Kopie statt Quelle)? Dann läuft es dem Zweck entgegen.

## Format und Drift

- Wissen soll dem **vorgegebenen Format** des KM folgen.
- Kein Upload fremder Formate (DOCX, PDF usw.) als zweite, parallele Wissensform.
- Drift: wenn Wissen in wechselnden Formaten und Ablagen existiert, steigen Suchkosten und Pflegeaufwand.
- System gibt Struktur vor; Ordnung soll aus der Funktionsweise kommen, nicht nur aus Disziplin der Anwender.

## Einmaligkeit

- Ein Dokument / ein Wissensstück **genau einmal** anlegen.
- Liegt es im KM, darf es nicht woanders als Quelle liegen – und umgekehrt.
- Spannung mit „extern verweisen“: bei externem Wissen hält das KM **nur den Verweis**, keine zweite Kopie.
- Sonst widersprechen sich Verweisen und Einmaligkeit.
- Doppelungen erzeugen Parallelstände, Unsicherheit welche Version gilt, höhere Suchkosten.

## Argumentationskette (für späteren Text)

1. Anschluss: Schmiermittel hat Suchkosten als Reibung angelegt; der Kontext-Post hat die Ordnung des Wissens über Zusammenhänge beschrieben.
2. These: KM hat den Zweck, diese Kosten zu senken.
3. Marktbild: Feature-Wachstum und Integration aller Wissensaustausch-Kanäle.
4. Gegenthese: eine Kernaufgabe sehr gut (finden und einordnen).
5. Vier Anforderungen: suchen, finden, festhalten, extern verweisen.
6. Prüffrage für Features.
7. Formatbindung, kein Drift durch Fremdformate.
8. Einmaligkeit; extern nur als Verweis, nicht als Kopie.
9. Schluss: KM, das Suchkosten nicht senkt oder neu erzeugt, verfehlt seinen Zweck. Struktur, Source of Truth für Wissensquellen und DocsOps gehören in [`km-system-struktur.md`](km-system-struktur.md), sofern daraus ein eigener Text wird. Suche im Detail ebenfalls offen halten.

## Offene Punkte vor dem Ausformulieren

- Arbeitstitel klären (Suchkosten? Anforderungen? Eine Sache sehr gut?).
- Ob die Feature-Prüffrage eigener Abschnitt oder Teil der Anforderungen wird.
- Wie hart „keine DOCX/PDF“ formulieren (Arbeitsregel vs. Übergang mit Import/Konvertierung).
- Verweis-Regel: Metadaten des externen Stücks (Titel, Ort, Stand, Zuständigkeit) gehören ins KM, der Inhalt nicht.
- Abgrenzung zu Transparenz/Zugriff aus dem Schmiermittel-Text: dort nennen, hier nicht neu auswalzen.
