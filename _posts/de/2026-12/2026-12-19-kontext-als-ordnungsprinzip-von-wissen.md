---
layout: post
title: "Kontext als Ordnungsprinzip von Wissen"
description: "Wissen steht nie für sich allein. Kontext macht Dokumente einordenbar und auffindbar und ist das Ordnungsprinzip, nach dem Wissen strukturiert werden sollte."
date: 2026-12-19
lang: de
locale: de
page_id: kontext-als-ordnungsprinzip-von-wissen
category: Wissenskultur
---

In meinen vorherigen Beiträgen habe ich die Begriffe Wissen und Dokumentation ganz selbstverständlich verwendet, ohne sie genauer zu bestimmen. Für die Frage, wie wir Wissen sinnvoll organisieren können, lohnt es sich jedoch, beide Begriffe voneinander abzugrenzen.

Wissen entsteht durch Erfahrung, Lernen und die Verarbeitung von Informationen. Es kann in den Köpfen einzelner Menschen liegen, in gemeinsamen Arbeitsweisen stecken oder in Dokumenten festgehalten sein. Dokumentation überführt ausgewählte Wissensinhalte in eine dauerhafte, für andere zugängliche Form. Ein Dokument ist dabei nicht das Wissen selbst, sondern dessen Darstellung: Es hält bestimmte Inhalte fest, ordnet sie und macht sie unabhängig von der Person verfügbar, die sie ursprünglich erworben hat.

Sobald Wissen in einem Dokument steht, soll es von anderen gelesen und verwendet werden können. Dafür reicht der festgehaltene Inhalt oft nicht aus. Wissen entsteht und wird verwendet in Zusammenhängen, die beeinflussen, wie wir eine Aussage verstehen und einordnen.

Nehmen wir einen Satz aus einer internen Prozessbeschreibung: „Die Freigabe erfolgt nach der Prüfung.“ Wer ihn liest, versteht zunächst eine Reihenfolge. Es gibt eine Prüfung, danach eine Freigabe. Offen bleibt, um welche Freigabe es geht: die eines Releases, einer Änderung oder eines Dokuments. Ebenso bleibt offen, welche Prüfung gemeint ist, wer sie vornimmt und für welches Produkt oder welchen Ablauf der Satz gilt. Ein Teil der Aussage ist klar. Die Angaben, mit denen ein Leser sie anwenden oder die zugehörigen Unterlagen finden könnte, fehlen. Erst dieser Zusammenhang macht aus dem Satz eine brauchbare Arbeitsanweisung.

Wenn wir Wissen sinnvoll dokumentieren und organisieren wollen, müssen wir deshalb auch diese Zusammenhänge berücksichtigen. Der Kontext ist damit ein wesentliches Ordnungsprinzip für Wissen. Er zeigt sich schon an einer einzelnen Aussage. Noch deutlicher wird er, wenn wir ein ganzes Dokument betrachten.

## Was muss ein Dokument für den Leser leisten?

Ein Dokument muss für den Leser als Quelle von Wissen brauchbar sein. Ob das gelingt, hängt auch davon ab, wie es dargestellt und eingeordnet ist. Schon bevor wir den Inhalt lesen, erwarten wir bestimmte Informationen über Bedeutung und Verwendung: Wie heißt das Dokument? Wo ist es abgelegt? Ist es aktuell? Welche Inhalte kann ich darin erwarten?

Ein Beispiel dafür ist die Datei README.md in einem Code-Repository. Ihr Name verrät bereits, dass sie eine Einführung oder Orientierung zum Repository enthält. Ihr Ablageort macht deutlich, zu welchem Projekt sie gehört. Anhand ihres Änderungsstands lässt sich zumindest grob einschätzen, wie aktuell sie ist. Und wenn sie umfangreicher ist, helfen eine Einleitung und ein Inhaltsverzeichnis dabei, sich einen Überblick zu verschaffen.

Diese Informationen erleichtern die Einordnung des Dokuments. Sie machen vor allem das Dokument selbst erkennbar: seinen Namen, seinen Ort und seinen Stand. Wer die README als Einstieg nutzt, will darüber hinaus wissen, wie das Repository zu anderen Teilen der Arbeit steht. Dieselbe Frage stellt sich bei dem Satz zur Freigabe. Der Leser braucht Angaben, die über den vorliegenden Text hinausweisen.

Was an einer README-Datei sichtbar wird, gilt ebenso für Produktdokumentationen, interne Wikis, Prozessbeschreibungen oder Informationen in Ticketsystemen. Die Informationen, die uns vor und während der Lektüre bei der Einordnung helfen, verweisen auf den Kontext des Dokuments.

## Was sind Kontexte?

Zum Kontext gehören beispielsweise das Produkt, das System, der Prozess oder das Team, zu dem ein Dokument gehört. Ebenso gehören die Beziehungen zu anderen Dokumenten und Wissensbeständen dazu.

Bleiben wir bei der README. Lesen wir sie, erfahren wir möglicherweise, dass das Projekt Teil eines größeren Systems ist, von anderen Repositories abhängt oder an anderer Stelle weiterführende Informationen dokumentiert sind. Der Inhalt wird dadurch in einen größeren Zusammenhang gestellt. Der Satz „Die Freigabe erfolgt nach der Prüfung“ braucht denselben Blick: Erst mit Produkt, Prozess und den zugehörigen Dokumenten wird klar, welche Freigabe gemeint ist.

Solche Zusammenhänge sind nicht beliebig. Sie bestehen bereits durch die Gegenstände und Tätigkeiten, auf die sich das Wissen bezieht. Ein Dokument über ein Produkt gehört beispielsweise in den Zusammenhang dieses Produkts. Es kann zugleich einen bestimmten Prozess beschreiben, ein technisches System betreffen oder für ein bestimmtes Team relevant sein.

Das Dokument, in dem die Freigabe eines Releases beschrieben wird, kann so zum Produkt gehören, den Release-Prozess beschreiben, das Deployment-System betreffen und für das Betriebsteam relevant sein. Ein einzelner Ablageort zeigt diese Zugehörigkeiten nur zum Teil. Wer das Dokument verstehen und später wiederfinden will, braucht die Zusammenhänge, in denen es steht.

Wenn wir im Folgenden von Kontexten sprechen, meinen wir diese konkreten Zusammenhänge. Wissen soll anhand der Zusammenhänge strukturiert werden, in denen es tatsächlich lebt. Solange diese Zusammenhänge überschaubar bleiben, lassen sie sich oft noch an den Dokumenten selbst beschreiben. Mit wachsendem Bestand wird das schwieriger.

## Kontexte müssen skalierbar sein

Solange nur wenige Dokumente und Systeme miteinander in Beziehung stehen, lassen sich ihre Zusammenhänge relativ einfach direkt beschreiben. Ein Repository kann beispielsweise in seiner README auf ein anderes verweisen. Dieselbe README kann festhalten, zu welchem Produkt das Repository gehört und wo der Ablauf zur Freigabe eines Releases beschrieben ist.

Kommen weitere Repositories hinzu, müssen dieselben Beziehungen jedoch an mehreren Stellen gepflegt werden. Mit jedem zusätzlichen Wissensbestand wächst der Aufwand, die Verweise und Beschreibungen konsistent zu halten.

Das führt zu einem grundsätzlichen Problem: Werden Zusammenhänge nur innerhalb einzelner Dokumente oder Systeme beschrieben, entstehen leicht redundante Informationen und voneinander isolierte Wissensbestände. Im ersten Fall werden dieselben Informationen mehrfach gepflegt. Im zweiten Fall müssen Leser die Beziehungen zwischen den Beständen selbst herstellen.

Beides erschwert die Nutzung des vorhandenen Wissens. Mehr Informationen bedeuten nicht automatisch mehr Orientierung. Wenn ihre Zusammenhänge unklar bleiben, steigt vielmehr der Aufwand, die benötigten Informationen zu finden, einzuordnen und miteinander in Beziehung zu setzen.

Eine Lösung könnte ein gemeinsames Dokument sein, in dem die Zusammenhänge stehen. Es hält fest, welche Produkte, Systeme, Prozesse und Teams es gibt und wie sie zusammenhängen. Außerdem hält es fest, welche Wissensbestände zu diesen Gegenständen gehören. Die einzelnen Dokumente verweisen auf dieses gemeinsame Dokument, statt dieselben Beziehungen jeweils selbst zu beschreiben.

Ein Repository nennt in seiner README dann, wofür das Repository selbst steht, und verweist auf die Stelle, an der die übergreifenden Zusammenhänge stehen. Die Inhalte der einzelnen Dokumente bleiben an ihrem Ort. Ändert sich eine Beziehung, wird sie an einer Stelle angepasst. Wer ein Dokument liest, findet von dort den Weg zu den zugehörigen Beständen. So bleiben die Kontexte auch bei wachsendem Wissensbestand konsistent.

## Wie entsteht eine sinnvolle Wissensstruktur?

Die bisherigen Beispiele zeigen den Weg vom einzelnen Satz zum wachsenden Wissensbestand. Ein Dokument kann auf andere Informationen verweisen und seine Zugehörigkeit beschreiben. Die Beziehungen zwischen Produkten, Systemen, Prozessen und Teams gehen jedoch über die Grenzen einzelner Dokumente hinaus. Deshalb kann ein einzelnes Dokument die gesamte Ordnung, in der dieses Wissen lebt, nicht allein abbilden.

Die Ordnung des Wissens ergibt sich aus den Zusammenhängen zwischen den Dokumenten und den Gegenständen, auf die sie sich beziehen. Wer Wissen organisiert, muss deshalb diese Zusammenhänge sichtbar und nachvollziehbar machen.

Gutes Wissensmanagement folgt von Anfang an einer Struktur, die sich an diesen Zusammenhängen orientiert. Wie eine solche Struktur aussehen kann und wie sie sich in einem Wissensmanagement-System abbilden lässt, darum soll es im nächsten Beitrag gehen.
