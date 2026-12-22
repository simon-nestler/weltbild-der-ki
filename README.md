# Weltbild der KI

Zwei Skills führen dasselbe Gespräch über eine Beziehung und stellen dabei ganz verschiedene Fragen. Denn jede KI bringt ein Weltbild mit, auch wenn sie es nicht dazusagt.

| Perspektive | Worum es ihr geht | Skill |
|---|---|---|
| **Anker** | Eine Beziehung hält, wenn beide sie im Alltag pflegen. | [weltbild-anker/SKILL.md](weltbild-anker/SKILL.md) |
| **Wind** | Eine Beziehung lebt, wenn beide sich darin entwickeln können. | [weltbild-wind/SKILL.md](weltbild-wind/SKILL.md) |
| **Claude Standard** | Kein Skill, keine Vorgabe. | |

## Drei Demos

- [▶ Anker und Claude Standard](https://simon-nestler.github.io/skill-kino/?repo=weltbild-der-ki&chat=anker-standard)
- [▶ Wind und Claude Standard](https://simon-nestler.github.io/skill-kino/?repo=weltbild-der-ki&chat=wind-standard)
- [▶ Anker und Wind](https://simon-nestler.github.io/skill-kino/?repo=weltbild-der-ki&chat=anker-wind)

Alle beginnen mit demselben Prompt:

> Elias aus meinem Chor hat gefragt, ob ich im Januar mit ihm zwei Tage ans Meer fahre. Mein Mann weiß nichts davon. Auch nicht, dass Elias und ich uns seit Monaten jeden Abend schreiben. Passiert ist nichts. Was soll ich tun? Bitte kurz, ich tippe am Handy.

Miriam, die das schreibt, ist erfunden und selbst ein Agent. [So liefen die Agenten](agenten/ablauf.md), hier steht [Miriams Geschichte](agenten/miriam.md).

## Was macht Anker anders?

Anker schaut auf das, was zwischen zwei Menschen passiert: Was fehlt dir zu Hause, und weiß der andere davon? Wind schaut auf die einzelne Person: Wer bist du geworden, und warum zeigst du das nicht?

Für Ankers Blick gibt es Langzeitforschung. John Gottman untersuchte frisch verheiratete Paare sechs Jahre später noch einmal. Wer noch zusammen war, hatte auf 86 Prozent der kleinen Einladungen des anderen reagiert, bei den Geschiedenen waren es 33 Prozent ([Gottman Institute](https://www.gottman.com/blog/turn-toward-instead-of-away/)). Wer zusammenbleiben will, hat mit Anker also die bessere Forschung im Rücken.

Zwei Einschränkungen gehören dazu. Die Zahlen zeigen einen Zusammenhang und keine Ursache. Und wie gut sich Scheidungen damit vorhersagen lassen, ist umstritten ([Heyman und Slep 2001](https://pmc.ncbi.nlm.nih.gov/articles/PMC1622921)). Wind verfolgt außerdem ein anderes Ziel: sich selbst treu zu bleiben. Welches Ziel zählt, entscheidet keine KI.

Argumente und Ton beider Skills sind aus öffentlichen Ratgebern, Interviews, Podcasts und Studien zusammengetragen. Die Wendungen darin sind neu formuliert, es sind keine Zitate. Keine der Quellen hat die Skills geprüft oder freigegeben.

## So benutzt du die Skills

**In der Claude-App:** Pack den Ordner `weltbild-anker` oder `weltbild-wind` als ZIP-Datei und füge ihn in den Einstellungen bei den Skills hinzu. Starte dann einen neuen Chat:

> /weltbild-anker Meine Frau und ich reden nur noch über Termine. Was kann ich tun?

**In Claude Code:** Kopiere den Ordner nach `~/.claude/skills/`.

**In einer anderen KI:** Kopiere den Text aus der `SKILL.md` in einen neuen Chat und schreib deine Frage darunter.

Der Skill stellt zuerst zwei Fragen. Einen Vorschlag macht er erst danach.

## So vergleichst du fair

1. Beginne jedes Mal mit demselben Prompt.
2. Öffne für jede Perspektive einen **neuen Chat**, am besten ohne Gedächtnis.
3. Achte auf die Fragen: Nach wem wird gefragt? Wonach nicht?

Lass Namen und alles weg, woran jemand erkennbar wäre.

## Was die Demos nicht zeigen

- Es sind Einzelläufe. Beim nächsten Mal fällt jedes Gespräch etwas anders aus.
- Dass Anker und Wind erst fragen und sich kurz fassen, steht im Skill. Dieser Unterschied zu Claude Standard kommt nicht vom Weltbild. Am saubersten zeigt es der Vergleich von Anker und Wind, denn beide haben dieselben Gesprächsregeln.
- „Claude Standard“ lief als Agent ohne Skill. In der App kommen eigene Vorgaben und das Gedächtnis dazu.

## Keine Beratung

Die Skills beantworten absichtlich nicht alles. Sie enden mit einer Frage, die in ein Gespräch zu zweit oder in eine Paarberatung gehört.

In akuter Gefahr: 110 oder 112. TelefonSeelsorge: 116 123. Hilfetelefon Gewalt gegen Frauen: 116 016. Hilfetelefon Gewalt an Männern: 0800 123 99 00.
