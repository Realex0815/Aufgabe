# Aufgabe
Musste dieses Repository für eine Schulaufgabe erstellen
# 🐍 Ein kleiner Umweg zur Hauptsache: `main()` und `__name__`

Wenn man anfängt, sich mit Python etwas intensiver zu beschäftigen, stolpert man früher oder später über ein Konstrukt, das auf den ersten Blick unscheinbar wirkt, aber bei näherem Hinsehen erstaunlich viel Bedeutung trägt. Die Rede ist von dieser Zeile:

```python
if __name__ == "__main__":
```

Und irgendwo darüber oder darunter findet sich oft eine Funktion namens `main()`. Doch warum gibt es das überhaupt? Könnte man den Code nicht einfach direkt ausführen, so wie er da steht?

Nun ja… ja, könnte man. Aber genau hier beginnt die eigentliche Geschichte.

---

## 🤔 Die Sache mit der Struktur

Stell dir vor, ein Python-Skript ist nicht nur dafür gedacht, einmal ausgeführt zu werden, sondern vielleicht auch später von einem anderen Skript **importiert** wird. Plötzlich ist dein Code nicht mehr nur ein „Programm“, sondern auch ein „Modul“.

Und genau hier wird es interessant:
Python führt beim Import **alles aus**, was nicht irgendwie geschützt ist. Das heißt, ohne zusätzliche Vorsichtsmaßnahmen würde dein gesamter Code einfach loslaufen – auch dann, wenn du das gar nicht willst.

---

## 🧠 Der Gedanke hinter `__name__`

Python gibt jedem Skript einen Namen. Wenn du eine Datei direkt startest, dann ist dieser Name:

```python
"__main__"
```

Wenn du die Datei hingegen importierst, dann entspricht `__name__` dem Dateinamen (ohne `.py`).

Das bedeutet:
Man kann unterscheiden, **wie** eine Datei gerade verwendet wird.

---

## 🚪 Die „Tür“ zum Programm

Und genau hier kommt diese berühmte if-Abfrage ins Spiel:

```python
if __name__ == "__main__":
    main()
```

Man kann sich das wie eine Tür vorstellen, die nur dann aufgeht, wenn das Skript direkt gestartet wird. Wird es importiert, bleibt diese Tür geschlossen – und der Code dahinter wird nicht automatisch ausgeführt.

---

## 🏗️ Warum überhaupt `def main()`?

Jetzt könnte man sagen: „Warum nicht einfach den Code direkt unter die if-Abfrage schreiben?“
Das wäre tatsächlich möglich. Aber Funktionen bringen Struktur, Übersicht und Wiederverwendbarkeit.

```python
def main():
    print("Programm startet hier")

if __name__ == "__main__":
    main()
```

Die Funktion `main()` dient hier quasi als **Einstiegspunkt** in dein Programm. Sie bündelt alles, was beim Start passieren soll, an einem Ort.

---

## 🔄 Ein bisschen Ordnung im Chaos

Wenn Programme größer werden, hilft diese Struktur enorm:

* Der eigentliche Ablauf steckt in `main()`
* Einzelne Aufgaben werden in weitere Funktionen ausgelagert
* Beim Import passiert nichts Ungewolltes

Man schafft also eine gewisse Trennung zwischen:

* **Definitionen** (Funktionen, Klassen)
* **Ausführung** (Start des Programms)

---

## 🧩 Fazit (oder auch nicht ganz)

Man könnte also sagen, dass `if __name__ == "__main__":` und `def main()` nicht unbedingt zwingend notwendig sind… aber irgendwie doch. Sie sorgen nicht für mehr Code, sondern für mehr Klarheit – auch wenn man das am Anfang vielleicht gar nicht merkt.

Oder anders gesagt:
Es ist ein kleines Detail, das erst dann wirklich Sinn ergibt, wenn man merkt, dass man es vermisst.

Und genau deshalb taucht es immer wieder auf.
