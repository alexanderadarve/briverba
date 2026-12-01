# Briverba

[Leer en español](README.md)

Briverba is an Android app for saving notes, ideas, phrases or words, connecting them to each other like a map, and reviewing them a little every day so you don't forget them.

It has been on Google Play since November 2026.

**[Get it on Google Play](https://play.google.com/store/apps/details?id=com.briverba.app)**

Website: [briverba.com](https://briverba.com)

<p>
  <img src="capturas/biblioteca.png" width="190" alt="Library of cards">
  <img src="capturas/mapa.png" width="190" alt="Map with the connected cards">
  <img src="capturas/conexiones.png" width="190" alt="Related cards">
  <img src="capturas/practica.png" width="190" alt="Daily practice">
</p>

## How it works

Everything you save is a card. A card can have its meaning, how it's pronounced and a longer note. When two cards are related, you connect them. Over time this builds a network that you can see as a map, or read chapter by chapter, like a book.

To practice, the app shows you the cards you need to review that day. If you forgot one, it comes back soon. If you remembered it, it comes back later and later, until you no longer forget it.

There are also ready-made card packs for learning English, Spanish, Latin, Ancient Greek and symbolic logic. The first level of each pack is free.

The app doesn't need an account, has no ads and works offline. It's available in 9 languages: Spanish, English, Hindi, Portuguese, French, German, Italian, Indonesian and Russian.

## How it's built

It's built with Unity 6 and C#. It has about 15,000 lines of code, and almost the whole interface is built from code.

For the Android-specific parts there are Java plugins: purchases with Google Play Billing, in-app updates, the rating window, reminders and saving the map image to the gallery. The voice uses Android's text-to-speech.

Data is stored on the phone itself, in a JSON file. You can make a backup to move it to another phone or to Drive, and export your cards to Excel.

The website briverba.com is made with HTML, CSS and JavaScript, in the same 9 languages.

## About the code

Briverba is a commercial product, so the app's source code isn't published here. If you'd like to see how I solved a particular part, I'm happy to show you.

Fredy Alexander Adarve, Medellín, Colombia.

alexanderadarve1203@gmail.com
