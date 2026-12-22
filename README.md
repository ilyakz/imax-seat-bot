<img src="assets/avatar.jpg" width="120" align="right" alt="">

# IMAX seat bot

**English** · [Deutsch](README.de.md) · [Русский](README.ru.md)

A Telegram bot that helps you get a good IMAX seat when everything is already sold out.

**[Open the bot in Telegram → @cinema_viewer_bot](https://t.me/cinema_viewer_bot)**

Free and open to everyone: tap **Start** and pick a film.
For now it is meant for about 20 people.

## What it does

- Watches the IMAX screens in **Karlsruhe** (Filmpalast am ZKM) and **Leonberg** (Traumpalast),
  plus the regular halls in Karlsruhe.
- Reports new showings at ten more IMAX screens: Bad Oeynhausen, Berlin (two), Bochum, Dortmund,
  Düsseldorf, Frankfurt, Hamburg, Leipzig and Oberhausen. It doesn't watch single seats there.
- Does the same for the IMAX in Prague (Flora), and also tells you when seats free up there (how many, not which).
- Shows only the cinemas you pick.
- Tells you when seats open up and links straight to the ticket shop.
- Shows the seat map, so you can see exactly what is free.
- Watches the best central rows. You can change the zone to suit you.
- Looks for several seats together if you are not going alone.
- Lets you pick films and showings from a list with buttons.
- Speaks English, German and Russian.

The bot doesn't buy or reserve tickets. You do that yourself on the cinema's website.

## What the map looks like

<img src="assets/hall.png" alt="Sample seat map: screen at the top, free seats in the chosen zone marked green and yellow">

This is a sample with made-up seats. Grey is taken, blue is free, green is free in your zone,
yellow has just opened up.

## The idea is open, feel free to copy it

Roughly how it works:

1. **Programme.** The bot regularly checks which showings exist and lists them.
2. **Snapshot.** For a chosen showing it remembers which seats are taken.
3. **Comparison.** On the next check it looks for seats that were taken and are now free.
4. **Filter.** It keeps only seats in your zone: rows, distance from the centre, seats together.
5. **Message.** It sends a picture of the hall and a link to the ticket shop. The first check is
   always silent, otherwise you would get every seat that was free anyway.

How to choose good rows:

- the screen should fill at least 60° of your view, which is the IMAX creators' own guideline;
- the top of the screen should be no more than 35° above eye level, or your neck gets tired;
- sit near the middle of the row, since both picture and sound are worse at the sides;
- reviews of the specific hall matter more than formulas.

If you build your own: read the cinema website's terms, ask for permission if they forbid
automated requests, check rarely and don't bypass any protection.

## Code

We can't publish the source code at the moment. If that changes, it will appear here.

---

Unofficial project, not affiliated with the cinemas or IMAX.
