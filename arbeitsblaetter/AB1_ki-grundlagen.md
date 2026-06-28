# Arbeitsblatt 1 – KI-Grundlagen & erster Kontakt


QNFQJE
## Teil 1 – Theorie (mit Hilfe der Hintergrund-Doku)

**1.1** Erkläre in einem Satz, was ein LLM bei jeder Eingabe eigentlich tut.

Ein LLM berechnet basierend auf dem eingegebenen Text Schritt für Schritt die statistische Wahrscheinlichkeit für das jeweils nächste Wort (Token) und setzt den Text so logisch fort.

**1.2** Was ist ein **Token**? Gib ein Beispiel.

Ein Token ist die Grundeinheit, in die eine KI Text zerlegt (Wort, Silbe oder Zeichen). Beispiel: Das Wort „Informatik“ wird in In, form und atik aufgeteilt.

**1.3** Das Modell „weiß" nichts, es rechnet mit Wahrscheinlichkeiten.
Deshalb kann es Antworten geben, die plausibel klingen, aber falsch sind.
Dieses Phänomen heißt Halluzination.

**1.4** Was bedeutet **nicht-deterministisch**? Nenne den Unterschied zu einer
C#-Methode, die ihr im Unterricht geschrieben habt.

nicht-deterministisch: Gleiche Eingabe führt nicht immer zum gleichen Ergebnis. Eine C#-Methode liefert bei gleichen Werten immer stur dasselbe Ergebnis, die KI würfelt quasi jedes Mal neu.


**1.5** Ordne zu, was die **Temperatur** bewirkt:

- niedrige Temperatur (0–0.3): Streng logisch, sachlich und wählt nur die sichersten Wörter.
- hohe Temperatur (0.8–1.5): Kreativer, erfinderischer, baut aber auch deutlich mehr Fehler ein.

---

## Teil 2 – Erster Kontakt mit der lokalen KI

> Voraussetzung: Open WebUI läuft, Modell `gemma3:1b` ist ausgewählt
> (siehe Arbeitsblatt 2, falls noch nicht installiert).

**2.1 Halluzination provozieren.** Stelle dem Modell eine sehr spezifische
Frage aus deiner Domäne, deren Antwort du selbst kennst. Notiere:

- Deine Frage: Wurde SQL 2026 gegründet?
- War die Antwort korrekt? X ja ☐ teilweise ☐ nein
- Was war falsch oder erfunden? Es wurde 1970 entdeckt. und nicht im September 2023.

**2.2 Gleiche Frage zweimal.** Stelle dieselbe Frage zweimal in zwei neuen
Chats. Sind die Antworten identisch?

X identisch ☐ leicht unterschiedlich ☐ stark unterschiedlich

Was sagt das über das Verhalten des Modells aus? Hat wenig Wissen und gibt falsche antworte.

Das zeigt das KI nicht fest programmiert ist, sondern bei jedem Chat neue Warscheinlichkeitspfade geht.

**2.3 Sprache testen.** Frage etwas auf Deutsch. Antwortet das Modell zuverlässig
auf Deutsch?  X ja ☐ nein – wechselt manchmal zu: Deutsch

**2.4 Grenzen des kleinen Modells.** `gemma3:1b` ist klein und schnell, aber
schwach. Notiere ein konkretes Beispiel, bei dem das Modell erkennbar an seine
Grenzen kommt:

Bei verschachteltem C#-Code vergisst das kleine Modell schnell schließende Klammern oder erfindet falsche Variablennamen.
---

## Teil 3 – Mini-Reflexion

**3.1** Warum kann man sich auf die Antworten dieses Modells (ohne weitere
Hilfsmittel) bei Fachfragen **nicht** verlassen?

Weil die KI kein echtes Logikverständnis besitzt, sondern Wörter nur so aneinanderreiht, dass sie oberflächlich plausibel klingen.

**3.2** Formuliere eine Vermutung: Wie könnte man dem Modell beibringen, bei
*deiner* Domäne korrektere Antworten zu geben? (Das ist das Thema von Tag 2.)

Man nutzt ein RAG-System, das zuerst in einer echten Doku nachschlägt und dem Modell den exakten Text als Spickzettel mitgibt. Alternativ trainiert man es direkt mit Fachdaten nach.

---

✅ **Geschafft, wenn:** Du Teil 1 ausgefüllt hast und mindestens eine
Halluzination selbst provoziert und dokumentiert hast.
