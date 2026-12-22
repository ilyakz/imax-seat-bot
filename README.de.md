<img src="assets/avatar.jpg" width="120" align="right" alt="">

# IMAX seat bot

[English](README.md) · **Deutsch** · [Русский](README.ru.md)

Ein Telegram-Bot, der dir hilft, einen guten IMAX-Platz zu bekommen, wenn schon alles ausverkauft ist.

**[Bot in Telegram öffnen → @cinema_viewer_bot](https://t.me/cinema_viewer_bot)**

Kostenlos und offen für alle: Tippe auf **Start** und wähle einen Film.
Vorerst ist er für etwa 20 Personen gedacht.

## Was er kann

- Beobachtet die IMAX-Säle in **Karlsruhe** (Filmpalast am ZKM) und **Leonberg** (Traumpalast),
  dazu die normalen Säle in Karlsruhe.
- Meldet neue Vorstellungen in zehn weiteren IMAX-Sälen: Bad Oeynhausen, Berlin (zwei), Bochum,
  Dortmund, Düsseldorf, Frankfurt, Hamburg, Leipzig und Oberhausen. Einzelne Plätze beobachtet er dort nicht.
- Macht dasselbe für das IMAX in Prag (Flora) und meldet dort auch frei gewordene Plätze (wie viele, nicht welche).
- Zeigt nur die Kinos, die du auswählst.
- Meldet sich, wenn Plätze frei werden, und verlinkt direkt zum Ticketshop.
- Zeigt den Saalplan, damit du genau siehst, was frei ist.
- Achtet auf die besten Reihen in der Mitte. Den Bereich kannst du anpassen.
- Sucht mehrere Plätze nebeneinander, wenn du nicht allein gehst.
- Filme und Vorstellungen wählst du per Knopf aus einer Liste.
- Spricht Deutsch, Englisch und Russisch.

Der Bot kauft oder reserviert keine Tickets. Das machst du selbst auf der Website des Kinos.

## So sieht der Saalplan aus

<img src="assets/hall.png" alt="Beispiel eines Saalplans: Leinwand oben, freie Plätze im gewählten Bereich grün und gelb markiert">

Ein Beispiel mit erfundener Belegung. Grau ist belegt, blau ist frei, grün ist frei in deinem
Bereich, gelb ist gerade frei geworden.

## Die Idee ist offen, mach sie gern nach

So funktioniert es grob:

1. **Programm.** Der Bot schaut regelmäßig, welche Vorstellungen es gibt, und listet sie auf.
2. **Momentaufnahme.** Für eine gewählte Vorstellung merkt er sich die belegten Plätze.
3. **Vergleich.** Beim nächsten Mal sucht er Plätze, die belegt waren und jetzt frei sind.
4. **Filter.** Übrig bleiben nur Plätze in deinem Bereich: Reihen, Nähe zur Mitte, Plätze zusammen.
5. **Nachricht.** Er schickt ein Bild des Saals und den Link zum Ticketshop. Die erste Prüfung
   bleibt immer still, sonst käme alles, was ohnehin frei ist.

So findest du gute Reihen:

- die Leinwand sollte mindestens 60° deines Blickfelds füllen, so der Richtwert der IMAX-Erfinder;
- die Oberkante der Leinwand sollte höchstens 35° über Augenhöhe liegen, sonst ermüdet der Nacken;
- sitz nah an der Mitte der Reihe, am Rand sind Bild und Ton schlechter;
- Erfahrungen von Besuchern mit dem jeweiligen Saal zählen mehr als Formeln.

Wenn du etwas Eigenes baust: Lies die Bedingungen der Kino-Website, frag um Erlaubnis, falls sie
automatische Abfragen verbieten, prüfe selten und umgehe keinen Schutz.

## Code

Den Quellcode können wir derzeit nicht veröffentlichen. Falls sich das ändert, erscheint er hier.

---

Inoffizielles Projekt, ohne Verbindung zu den Kinos oder IMAX.
