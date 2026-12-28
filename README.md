# mensch-aergere-dich-nicht-Strategie-Labor
Ein Simulator um zu zeigen, was die beste Strategie beim Mensch Ärgere Dich Nicht Spiel ist. 

Das große „Mensch ärgere Dich nicht“-Strategie-Experiment

In diesem Simulationsprojekt haben wir den deutschen Brettspiel-Klassiker in ein vollautomatisches HTML-Strategielabor verwandelt, um herauszufinden, welche Spielweise langfristig wirklich gewinnt.

Der Weg zum Ergebnis

• Vom 4er-Brett zur 24-Spieler-Liga: Um Sitzplatzvorteile und bestimmte Tischkonstellationen auszuschließen, wurde das Labor schrittweise erweitert – bis hin zu einer fairen Liga mit 24 Spielern (jeweils 4 Klone pro Strategietyp) und zufällig gelosten Spieltagen.
• Die 6 getesteten Spielertypen:
	• Typ A (Sprinter): Zieht kompromisslos immer die vorderste Figur.
	• Typ B (Karawane): Zieht immer die hinterste Figur.
	• Typ C (Zufall): Wählt rein zufällig unter allen regelkonformen Zügen.
	• Typ D (Jäger): Verfolgt und schlägt bevorzugt gegnerische Figuren.
	• Typ E (KI-1 – Taktik & Flucht): Weicht Verfolgern aus, schlägt bei Gelegenheit und rettet ins Ziel.
	• Typ F (KI-2 – Fokus & Ziel): Konzentriert sich wie Typ A auf die Spitze, nutzt aber direkte Ziel-Einläufe und vordere Schlagchancen.

Das Endergebnis (nach 10.000 Partien pro Strategietyp)


Rang	Strategietyp	Siegquote	Schläge	Erkenntnis
1.	Typ F (KI-2: Fokus & Ziel)	44,3 %	85.774	Minimale Optimierung an der Spitze
2.	Typ A (Vorderste Figur)	44,3 %	85.435	Praktisch gleichauf – das reine Optimum
3.	Typ E (KI-1: Taktik & Flucht)	36,3 %	131.916	Ausweichen und Jagen kosten wertvolles Tempo
4.	Typ C (Zufällige Figur)	14,5 %	91.744	Der Referenzwert für planloses Spielen
5.	Typ D (Jäger / Verfolger)	8,2 %	156.944	Die meisten Abschüsse, aber kaum Ziel-Fortschritt
6.	Typ B (Letzte Figur)	2,4 %	96.556	Dauerhaft im Kreuzfeuer, keine Figur kommt an


Die wichtigste Lektion für den nächsten Spieleabend

Bei Mensch ärgere Dich nicht verliert man nicht durch Pech, sondern durch Ablenkung: Wer gegnerische Figuren jagt oder hintere Figuren vorsichtig in Sicherheit bringt, verliert wertvolle Züge und bietet eine größere Angriffsfläche. Stumpf und konsequent immer die vorderste Figur ins Ziel zu bringen, ist mathematisch nahezu unschlagbar.
