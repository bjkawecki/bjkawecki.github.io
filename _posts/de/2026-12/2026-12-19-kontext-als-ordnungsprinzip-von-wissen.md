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

Wissen steht dabei nie vollständig für sich allein. Es entsteht und wird verwendet in Zusammenhängen, die beeinflussen, wie wir es verstehen und einordnen. Wer den Satz „Die Freigabe erfolgt nach der Prüfung“ liest, weiß noch nicht, welche Prüfung gemeint ist, wer sie vornimmt und wofür die Freigabe gilt. Erst der Zusammenhang macht daraus eine brauchbare Aussage. Wenn wir Wissen sinnvoll dokumentieren und organisieren wollen, müssen wir deshalb auch diese Zusammenhänge berücksichtigen. Der Kontext ist damit ein wesentliches Ordnungsprinzip für Wissen.

## Was muss ein Dokument für den Leser leisten?

Ein Dokument muss für den Leser als Quelle von Wissen brauchbar sein. Ob das gelingt, hängt auch davon ab, wie es dargestellt und eingeordnet ist. Schon bevor wir ein Dokument lesen, erwarten wir bestimmte Informationen über seine Bedeutung und Verwendung: Wie heißt es? Wo ist es abgelegt? Ist es aktuell? Welche Inhalte kann ich darin erwarten?

Ein Beispiel dafür ist die Datei README.md in einem Code-Repository. Ihr Name verrät bereits, dass sie eine Einführung oder Orientierung zum Repository enthält. Ihr Ablageort macht deutlich, zu welchem Projekt sie gehört. Anhand ihres Änderungsstands lässt sich zumindest grob einschätzen, wie aktuell sie ist. Und wenn sie umfangreicher ist, helfen eine Einleitung und ein Inhaltsverzeichnis dabei, sich einen Überblick zu verschaffen.

Diese Informationen erleichtern die Einordnung des Dokuments. Sie machen vor allem das Dokument selbst erkennbar: seinen Namen, seinen Ort und seinen Stand. Wer die README als Einstieg nutzt, will darüber hinaus wissen, wie das Repository zu anderen Teilen der Arbeit steht. Dafür braucht es Angaben, die über das einzelne Dokument hinausweisen.

Was bei einem Code-Repository anhand einer README-Datei sichtbar wird, gilt ebenso für Produktdokumentationen, interne Wikis, Prozessbeschreibungen oder Informationen in Ticketsystemen.

## Was sind Kontexte?

Die Informationen, die uns vor und während der Lektüre bei der Einordnung eines Dokuments helfen, verweisen auf seinen Kontext. Dazu gehören beispielsweise das Produkt, das System, der Prozess oder das Team, zu dem es gehört. Ebenso gehören die Beziehungen zu anderen Dokumenten und Wissensbeständen dazu.

Lesen wir die README-Datei eines Repositories, erfahren wir möglicherweise, dass das Projekt Teil eines größeren Systems ist, von anderen Repositories abhängt oder an anderer Stelle weiterführende Informationen dokumentiert sind. Der Inhalt des Dokuments wird dadurch in einen größeren Zusammenhang gestellt.

Solche Zusammenhänge sind nicht beliebig. Sie bestehen bereits durch die Gegenstände und Tätigkeiten, auf die sich das Wissen bezieht. Ein Dokument über ein Produkt gehört beispielsweise in den Zusammenhang dieses Produkts. Es kann zugleich einen bestimmten Prozess beschreiben, ein technisches System betreffen oder für ein bestimmtes Team relevant sein.

Ein Dokument zur Freigabe eines Releases kann so zum Produkt gehören, den Release-Prozess beschreiben, das Deployment-System betreffen und für das Betriebsteam relevant sein. Ein einzelner Ablageort zeigt diese Zugehörigkeiten nur zum Teil. Wer das Dokument verstehen und später wiederfinden will, braucht die Zusammenhänge, in denen es steht.

Wenn wir im Folgenden von Kontexten sprechen, meinen wir diese konkreten Zusammenhänge. Der Kontext als Ordnungsprinzip beschreibt also eine übergeordnete Idee von gutem Wissensmanagement: Wissen soll anhand der Zusammenhänge strukturiert werden, in denen es tatsächlich lebt.

## Kontexte müssen skalierbar sein

Solange nur wenige Dokumente und Systeme miteinander in Beziehung stehen, lassen sich ihre Zusammenhänge relativ einfach direkt beschreiben. Ein Repository kann beispielsweise in seiner README auf ein anderes verweisen. Kommen weitere Repositories hinzu, müssen dieselben Beziehungen jedoch an mehreren Stellen gepflegt werden. Mit jedem zusätzlichen Wissensbestand wächst der Aufwand, die Verweise und Beschreibungen konsistent zu halten.

Das führt zu einem grundsätzlichen Problem: Werden Zusammenhänge nur innerhalb einzelner Dokumente oder Systeme beschrieben, entstehen leicht redundante Informationen und voneinander isolierte Wissensbestände. Im ersten Fall werden dieselben Informationen mehrfach gepflegt. Im zweiten Fall müssen Nutzer die Beziehungen zwischen den Beständen selbst herstellen.

Beides erschwert die Nutzung des vorhandenen Wissens. Mehr Informationen bedeuten nicht automatisch mehr Orientierung. Wenn ihre Zusammenhänge unklar bleiben, steigt vielmehr der Aufwand, die benötigten Informationen zu finden, einzuordnen und miteinander in Beziehung zu setzen.

Eine Lösung könnte ein gemeinsames Dokument sein, in dem die Zusammenhänge stehen. Es hält fest, welche Produkte, Systeme, Prozesse und Teams es gibt und wie sie zusammenhängen. Außerdem hält es fest, welche Wissensbestände zu diesen Gegenständen gehören. Die einzelnen Dokumente verweisen auf dieses gemeinsame Dokument, statt dieselben Beziehungen jeweils selbst zu beschreiben.

Ein Repository nennt in seiner README dann, wofür das Repository selbst steht, und verweist auf die Stelle, an der die übergreifenden Zusammenhänge stehen. Die Inhalte der einzelnen Dokumente bleiben an ihrem Ort. Ändert sich eine Beziehung, wird sie an einer Stelle angepasst. Wer ein Dokument liest, findet von dort den Weg zu den zugehörigen Beständen. So bleiben die Kontexte auch bei wachsendem Wissensbestand konsistent.

## Wie entsteht eine sinnvolle Wissensstruktur?

Die bisherigen Beispiele zeigen, dass Dokumente Wissen festhalten. Ein Dokument kann auf andere Informationen verweisen und seine Zugehörigkeit beschreiben. Die Beziehungen zwischen Produkten, Systemen, Prozessen und Teams gehen jedoch über die Grenzen einzelner Dokumente hinaus. Deshalb kann ein einzelnes Dokument die gesamte Ordnung, in der dieses Wissen lebt, nicht allein abbilden.

Die Ordnung des Wissens ergibt sich aus den Zusammenhängen zwischen den Dokumenten und den Gegenständen, auf die sie sich beziehen. Wer Wissen organisiert, muss deshalb diese Zusammenhänge sichtbar und nachvollziehbar machen. Der Kontext ist somit ein grundlegendes Ordnungsprinzip für die Dokumentation von Wissen.

Gutes Wissensmanagement folgt von Anfang an einer Struktur, die sich an diesen Zusammenhängen orientiert. Wie eine solche Struktur aussehen kann und wie sie sich in einem Wissensmanagement-System abbilden lässt, darum soll es im nächsten Beitrag gehen.
