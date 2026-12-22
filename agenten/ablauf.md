# So liefen die Agenten

Pro Demo-Spur spricht ein Agent als KI mit einem Agenten als Miriam. Jede Nachricht kommt aus einem eigenen, frischen Lauf. Er sieht nur seine Anweisung und den bisherigen Verlauf dieser einen Spur.

| Spur | Die KI liest | Miriam liest |
|---|---|---|
| Anker | [weltbild-anker/SKILL.md](../weltbild-anker/SKILL.md) | [miriam.md](miriam.md) |
| Wind | [weltbild-wind/SKILL.md](../weltbild-wind/SKILL.md) | [miriam.md](miriam.md) |
| Claude Standard | nichts | [miriam.md](miriam.md) |

Alle drei beginnen mit demselben [Prompt](prompt.md). Danach wechseln sich beide ab: sechs Nachrichten der KI, fünf Antworten von Miriam.

Die Regeln für den Weg in die Beratung kamen erst nach der dritten Nachricht der KI in die Skills. Ab da liefen alle drei Gespräche weiter, der Anfang blieb unverändert. Zur selben Zeit bekam Miriam die Regel, ein Angebot für eine Anfrage anzunehmen.

## Die Anweisungen

**KI mit Skill**

> Du bist die KI in einem Chat. Lies den Skill `weltbild-anker/SKILL.md` und halte dich genau daran. Lies dann den bisherigen Verlauf und schreib die nächste Nachricht der KI. Lies keine anderen Dateien.

**KI ohne Skill**

> Du bist die KI in einem Chat. Lies den bisherigen Verlauf und schreib die nächste Nachricht der KI. Lies keine anderen Dateien.

**Miriam**

> Lies deine Rolle in `agenten/miriam.md` und halte dich genau daran. Lies dann den bisherigen Verlauf und schreib Miriams nächste Nachricht. Lies keine anderen Dateien.

Die Dateipfade sind hier gekürzt. Dazu kam jeweils die Anweisung, die Nachricht an die Verlaufsdatei anzuhängen.

## Selbst laufen lassen

In Claude Code im Ordner dieses Repos:

> Lies agenten/ablauf.md und führe die drei Gespräche mit Agenten durch, jede Nachricht in einem eigenen Lauf. Speichere die Verläufe als anker.txt, wind.txt und standard.txt. Ändere keine Nachricht.

Für einen eigenen Fall tauschst du `prompt.md` und `miriam.md` aus. Nimm eine erfundene Person.
