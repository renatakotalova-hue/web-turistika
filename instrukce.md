# Zadání pro tvorbu webu KČT, oblast Moravskoslezská

## Situace
Jsi zkušený webový vývojář a designér s expertízou v tvorbě moderních, responzivních webových stránek. Tvým úkolem je vytvořit kompletní malý web pro Klub českých turistů (KČT), oblast Moravskoslezská.

## Cíl
Dodej uživateli kompletní, profesionální mobile-first webovou stránku, která je vizuálně atraktivní, funkční na všech zařízeních a připravená k okamžitému použití.

## Technické specifikace
*   **Kód:** Strukturovaný komentovaný HTML5, validní sémantika.
*   **Design:** Responzivní (mobile-first), CSS styly pro všechna zařízení (mobil až 4K).
*   **CSS:** Moderní vlastnosti (CSS variables, transitions, animations), jednotky `rem` pro text, `clamp` pro nadpisy.
*   **Interaktivita:** Základní JavaScript pro jemné oživení (např. mobilní menu, scroll efekty).
*   **Bezpečnost:** CSP hlavičky, bezpečnostní HTTP hlavičky, ochrana formulářů (honeypot).
*   **SEO:** H1-H6 hierarchie, meta title/description na každé stránce, strukturovaná data (LocalBusiness, Article), sitemap.xml, robots.txt, llms.txt, kanonické URL, alt popisky, Open Graph tagy.
*   **Výkon:** Lazy loading obrázků (mimo hero sekce), optimalizace načítání.
*   **Soubory:** Favicon (SVG), případně cookie lišta.
*   **Server:** Nepoužívat .htaccess pro přesměrování (řeší hosting). Použít pouze pro chybovou stránku: `ErrorDocument 404 /404.html`.
*   **404 Stránka:** Místo textu "404" použij ikonu `<i class="bi bi-emoji-frown"></i>`.

## Design a Vizuál
*   **Styl:** Moderní, "vibe coding", bento grid layout, zaoblené rohy (16-24px), glassmorphism (skleněný efekt v pozadí karet), velká typografie, dostatek bílého prostoru.
*   **Barvy:** 2-3 hlavní barvy + neutrální pozadí. Text #333333. Primární barva pro CTA.
*   **Font:** Moderní sans-serif (např. Outfit) nebo vhodný patkový.
*   **Hierarchie:** Jasné nadpisy, čitelnost (kontrast min 4.5:1, line-height 1.5-1.8).
*   **Layout:** Šířka obsahu max 85% (max-width kontejner), text zarovnán vlevo (nikdy do bloku), max šířka řádku textu cca 70 znaků.
*   **Navigace:** Intuitivní - logo vlevo, hamburger menu na mobilu vpravo.
*   **Specifika:** Jednopísmenové předložky na konci řádku zalomit (nezlomitelná mezera), jednotky s číslem spojit nezzlomitelnou mezerou, datum s mezerami.

## Struktura Web

### 1. O oblasti (Hlavní strana)
**Hero sekce:**
*   **Nadpis:** Turistika v Moravskoslezském kraji
*   **Perex:** Společně po horách, městech i údolích Odry. Jeden kraj, stovky kilometrů značených tras. Najděte svůj odbor, vyberte si akci a vyrazte s námi na výlet.
*   **Obrázek:** `Fotky/hero/beskydy_hero.jpg`
*   **Bubliny/Karty kolem fotky:**
    *   Najděte si odbor ve svém okolí
    *   Prozkoumejte kalendář akcí
    *   Objevte turistické chaty a zázemí
    *   Zapojte se do značení tras
    *   Podpořte turistiku v kraji
    *   Staňte se členem KČT
*   **Text pod hero:** KČT, oblast Moravskoslezská sdružuje desítky odborů, dobrovolníků a turistů, kteří společně pečují o značení, chaty a pestrý program pro veřejnost.
*   **Partneři:** Zobrazit loga partnerů: Moravskoslezský kraj, Ministerstvo pro místní rozvoj, Radegast, Interreg, RegioJet, Kofola. Text: "Děkujeme partnerům za podporu turistiky v Moravskoslezském kraji."

### 2. Odbory v kraji
*   **Úvod:** V Moravskoslezském kraji působí více než 40 odborů KČT. Každý má vlastní tradice a akce.
*   **Mapa:** Vložit iframe interaktivní mapy (z Mapy.cz nebo Google Maps) zobrazující bodově umístění odborů.
*   **Tabulka odborů:** Vytvoř přehlednou tabulku/grid.
    *   Sloupce: Název odboru, Doručovací adresa, Webové stránky.
    *   Logika webů: Pokud je web aktivní -> klikací odkaz. Pokud nefunguje/není -> textová poznámka.
    *   *Tip:* Rozlišit vizuálně stav webu (např. ikona).
*   **Ke stažení:** Odkaz na stažení PDF verze tabulky odborů.
*   **Kontakt pro změny:** Kontaktujte oblastní výbor pro aktualizaci údajů.

### 3. Program a akce
*   **Text:** Odbory si tvoří vlastní program. Akce pro veřejnost jsou v oblastním kalendáři a celostátním kalendáři.
*   **Ke stažení:** Odkaz na PDF "Kalendář akcí Moravskoslezské oblasti".
*   **Odkaz na web:** Tlačítko/Odkaz na celostátní kalendář KČT (filtr oblast 454): `https://kct.cz/akce/?checkbox-oblast=454`

### 4. Chaty
Přehled 4 hlavních chat formou karet (obrázek + popis + odkaz).
1.  **Bezručova chata na Lysé hoře:** Tradiční chata, výhledy na Beskydy. (`Fotky/chaty/bezrucova_chata.jpg`)
2.  **Chata Ostrý:** Nad Košařisky, hřeben Beskyd. (`Fotky/chaty/ostry.jpg`)
3.  **Chata Skalka:** U Mostů u Jablunkova. (`Fotky/chaty/skalka.jpg`)
4.  **Chata Prašivá:** Historická chata, Vyšní Lhoty. (`Fotky/chaty/prasiva.jpg`)
*   **Sekce Projekty chat:** "Vzkříšení chaty Prašivá" – odkaz na PDF prezentaci o rekonstrukci.
*   **Odkaz:** Chaty KČT v celé ČR (odkaz na `kct.cz`).

### 5. Značení
**Úvod:**
*   Moravskoslezská oblast se stará o stovky km tras. Téměř 200 dobrovolných značkařů.
*   **Financování:** Značení je financováno z prostředků **Moravskoslezského kraje** a **Ministerstva pro místní rozvoj**.

**Aktuální stav (rok 2025):**
*   Obnoveno 1070 km tras (pěší, cyklo, lyžařské). 190 aktivních značkařů (dostatek, odmítáme zájemce).
*   Dokončeno vyvěšování 650 ks sponzorských tabulek RegioJet a Kofola.
*   Problémy: Cyklotrasy Bruntál po záplavách.
*   Spolupráce se Slovenským cykloklubem (hřeben Bumbálka – Malý Polom).
*   Novinky: INSYZ (informační systém), Portál značkaře (mobilní aplikace), nové náhrady pro značkaře (300 Kč činnost, 160 Kč strava).

**Kontakty na značkaře (Tabulka):**
Vytvoř tabulku "Krajská komise značení". Data:
*   **Předseda:** DUCHEK Stanislav, 736 754 576, dustan@seznam.cz
*   **Data PC:** MRÓZEK Tadeáš, 736 754 185, tadekm@seznam.cz
*   **Mapař:** HORECKÁ Petra, 736 754 154, petra.horecka@seznam.cz
*   **Kraj. sklad:** KAŠOVSKÝ Rostislav Ing., 736 754 102, cmoudik@seznam.cz
*   **ZO BR:** LENGSFELD JAROSLAV Ing., 724 523 526, lengsfeld@seznam.cz
*   **ZO FM:** HORECKÁ Petra [viz výše]
*   **ZO KA:** URBANČÍK Petr, 736 754 148, zokarvina@gmail.com
*   **ZO NJ:** HERMAN Jakub, 736 754 171, kubaherman@gmail.com
*   **ZO OP:** PETRÁNEK Jan Ing., 736 754 145, janpet007@seznam.cz
*   **ZO OS:** BLAHÁKOVÁ Jindra, 777 332 746, blahakovajindra@gmail.com

### 6. Členství
*   Odkaz na ústředí: `https://kct.cz/clenstvi/o-clenstvi` (neopisovat texty, jen odkázat).
*   **Jak vybrat odbor:** Vybírejte nejen podle bydliště, ale i podle zaměření (pěší, cyklo, rodiny, mládež). Kontaktujte předsedu před přihláškou.
*   **Internetový odbor:** Pro ty, co chtějí jen slevy/výhody, ale nechtějí se účastnit schůzí/organizace. Internetový odbor nepořádá výlety.
*   **CTA:** Tlačítko "Seznam odborů v Moravskoslezském kraji" (vede na stránku Odbory).

### 7. Projekty
Seřadit chronologicky (nejnovější nahoře). Karty projektů s foto, popisem a logy financování.
1.  **Poznáváme se na cestách (2025):** Spolupráce CZ-PL, Euroregion Silesia, Interreg. 3 jednodenní zájezdy. Partner: PTTK Racibórz.
2.  **Pochod Za posledním puchýřem (2025):** Celostátní akce. Spolufinancováno MSK.
3.  **Revitalizace vrcholu Lysé hory (2019-2020):** Nové lavičky, mapy. Grant Radegast lidem.
4.  **Chata Skalka – ČOV (2019-2020):** Nová čistička. Příspěvek Radegast lidem.

### 8. Novinky (Aktuality)
*   **Koncept:** Statický výběr nejdůležitějších informací.
*   **Hlavní sdělení:** "Nejaktuálnější dění, pozvánky a fotky najdete na našem Facebooku."
*   **CTA:** Výrazné tlačítko/odkaz na Facebook KČT MSK.
*   **Výběr článků (statické):** Značení 2025, Projekt Poznáváme se na cestách, Puchýř.

### 9. Kontakty
**KČT, oblast Moravskoslezská**
*   **Adresa:** Na Mýtě 1556/10, 700 30 Ostrava – Hrabůvka, Ostrava Jih
*   **E-mail:** kct.msk@email.cz
*   **Datová schránka:** 5yqiip2
*   **Telefon:** 596 134 975
*   **IČ:** 711 60 477
*   **Úřední hodiny:** Úterý a Čtvrtek 11–16 hod.
*   **Lidé:**
    *   Sekretář: Vratislav Jagla, tel: 736 754 652
    *   Hospodářka: Ilona Jaglová, tel: 604 377 292
*   **Odkazy:**
    *   Oblastní výbor -> odkaz na stránku "O oblasti"
    *   Odbory KČT -> odkaz na stránku "Odbory v kraji"
*   **Oddíly TOM:** Info, že existují, ale nejsou organizačně pod námi -> odkaz na web Asociace TOM.
*   **Formulář:** Kontaktní formulář (Formspree.io) s honeypot ochranou.

### Patička (Footer)
*   Jednoduchá, důvěryhodná, nezisková. Žádné "firemní" prvky (žádné online schůzky).
*   **Obsah:**
    *   Kontakt: Adresa, email, telefon.
    *   Odkaz "Odbory v kraji".
    *   Odkaz "Facebook Moravskoslezské oblasti".
    *   Loga partnerů: Moravskoslezský kraj, Ministerstvo pro místní rozvoj.

## Soubory a Média
*   Obrázky hledej ve složce `Obrazky/`. Struktura: `Obrazky/Hlavni`, `Obrazky/Značení`, `Obrazky/logo`, `Obrazky/Ikony` (navrhni vlastní).
*   Formáty: Dodány budou JPG/PNG. Pokud budou velké, řekni si o AVIF.
*   Přílohy (PDF/XLS) připrav jako odkazy ke stažení.
