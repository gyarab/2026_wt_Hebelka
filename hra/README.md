# Hádání čísel

Autor: Jonáš Hebelka

## 1. Popis herní logiky

* **Začátek hry:** Na hrací ploše se z pole v JavaScriptu vygeneruje mřížka 24 karet s čísly od 1 do 24. Počítač náhodně vybere jedno tajné číslo (od 1 do 24) a nastaví počítadlo pokusů na 0.
* **Průběh hry:** Hráč kliká na jednotlivé karty s čísly.
* **Reakce na kliknutí:**
  * Počet pokusů se zvýší o 1.
  * Pokud je kliknuté číslo menší než tajné číslo, karta se označí třídou pro nízký tip (modře) a text na stránce napoví „Hledej větší číslo“.
  * Pokud je kliknuté číslo větší než tajné číslo, karta se označí třídou pro vysoký tip (oranžově) a text napoví „Hledej menší číslo“.
  * Na již kliknutou kartu nejde kliknout znovu.
* **Konec hry:** Jakmile hráč klikne na kartu s tajným číslem, karta zezelená, další klikání se zablokuje a přímo na stránce se zobrazí zpráva o výhře spolu s celkovým počtem pokusů.
* **Nová hra:** Kliknutím na tlačítko „Nová hra“ se vymažou barevné třídy ze všech karet, vynuluje se počítadlo pokusů, zmizí výherní zpráva a počítač vylosuje nové tajné číslo.

## 2. Uživatelské rozhraní (UI)

Stránka je postavená na Bootstrapu 6 a obsahuje tyto sekce:
1. **Navbar:** Horní lišta s názvem hry a odkazy na sekce (na mobilu se sbalí do hamburger menu).
2. **Úvod (Hero):** Krátké přivítání a tlačítko pro rychlý přesun ke hře.
3. **Hra:** Stavový řádek (nápověda, počet pokusů, tlačítko Nová hra) a hrací mřížka (grid) s 24 čísly.
   * **Responzivita:** Na mobilu má mřížka 4 sloupce, na tabletu (od `md`) 6 sloupců a na počítači (od `lg`) 8 sloupců.
4. **Pravidla:** Stručný návod, jak hru hrát.
5. **Patička:** Jméno autora a rok.

### Wireframy

![Wireframe desktop](wireframe-desktop.jpg)
![Wireframe mobil](wireframe-mobil.jpg)

## 3. Assets (obrázky a ikony)

Hra nepoužívá externí obrázky karet, čísla se generují pomocí JavaScriptu a stylují v CSS.
* `wireframe-desktop.jpg` – návrh rozložení stránky pro počítač (vlastní kresba).
* `wireframe-mobil.jpg` – návrh rozložení stránky pro mobilní telefon (vlastní kresba).
* Emoji použité v textu: 🎯 (cíl/výhra), ⬆️ (větší číslo), ⬇️ (menší číslo).

## 4. Zdroje

* Šablona projektu a zadání z předmětu Webové technologie.
* Dokumentace Bootstrap 6 (grid systém a komponenty).
* AI nástroj (Gemini) – pomoc se strukturou zadání v README a návrhem herní mechaniky.
