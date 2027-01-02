# Niky's Kitchen – kniha projektu

Sem se zapisuje jen to, na čem jsme se v chatu **shodly**. Nápady, o kterých ještě nevíme, patří do části 💡 Nápady.
Poslední aktualizace: 2027-01-02

---

## 🎯 O projektu

* **Co to je:** web a blog o zdravém jídle a pečení + webová appka **Jídlo od A–Z**. Později obchod s digitálními produkty (e-booky, online kuchařka, kurzy).
* **Proč:** ulehčit lidem zdravé stravování – jasná odpověď na „co mám dnes jíst a kolik“, bez složitého počítání.
* **Pro koho:** ženy i muži 18+, kteří berou zdravý životní styl jako investici do budoucna, ale nemají moc času. Chtějí zhubnout, udržet formu, nebo nabrat svaly.
* **Jak mluvíme:** přátelsky, tykáme, jako kamarádka. Žádná falešná hodnocení ani zdravotní sliby.
* **Jak to do sebe zapadá:** web přivádí čtenáře (recepty, články) → appka jim pomáhá v praxi (kolik jíst, co uvařit, co koupit) → obchod nabídne plány, e-booky a kurzy, které jdou do hloubky.

---

## 🌐 Web

**Nový web (Next.js) – online:** https://4613nikola-oss.github.io/nikys-kitchen-web/
* 17 receptů (slané, sladké, nápoje) a 6 článků, česky i anglicky, propojené mezi sebou
* recepty a články jsou v databázi, přepočet porcí, alergeny, maskot Tečka
* README na GitHubu se screenshoty, schématem a popisem, co projekt řeší

**Starý web (čisté HTML)** – běží dál jen jako archiv, dokud nový nepřevezme všechno:

| Stránka | Co obsahuje | Stav |
|---|---|---|
| Domů | úvod s videem, záložky s recepty, výhody, pozvánka do appky, náhled galerie | ⚠️ chybí video, hodnocení „★ 5.0“ nejsou skutečná |
| Recepty → Slané | Koláč od Niky + 3 kategorie | ⚠️ kategorie bez receptů |
| Recepty → Sladké | 3 kategorie | ⚠️ zatím bez receptů |
| Recepty → Nápoje | 3 kategorie, článek o ginger shotu | ⚠️ recepty na ledovou kávu a okurkovou limonádu jsou napsané, ale nejsou vložené |
| Články | přehled článků, boční panel | ❌ ukazuje 3 vymyšlené články, skutečné tam chybí |
| Galerie | karusel podle kategorií | ⚠️ místo fotek zástupné texty |
| O mně | krátké představení | ✅ |

**Hotové články (složka `clanky/`):** Kolik toho vlastně sníst? (s kalkulačkou) · Když přijdeš domů unavená · Proč po některém jídle hned hladovíš · Trávení po tréninku · Letní ovoce a bylinky v nápojích · Kalkulačka příjmu

**Detail receptu:** `recepty/Kolac.html` je nejpropracovanější (suroviny, postup, fotky), ale nefunguje v něm přepočet porcí.

**Menu (platí pro všechny stránky):** Domů · Recepty ▾ (Slané, Sladké, Nápoje) · Články · Aplikace · Galerie · O mně

---

## 📱 Aplikace Jídlo od A–Z

**Stav:** hotová první verze, veřejně online: https://4613nikola-oss.github.io/jidlo-od-a-z/

**Co umí:**
* **Profil** – z věku, váhy, výšky, pohybu a cíle (hubnout / udržet / nabrat) spočítá denní příjem
* **Můj den** – rozdělí příjem na snídani, oběd, večeři a svačinu, navrhne recepty a počet porcí
* **Lednička** – podle toho, co máš doma, ukáže, co uvaříš a co chybí
* **Recepty** – slané, sladké, nápoje, s hledáním
* **Nákup** – nákupní seznam z receptů, celého dne nebo ledničky
* doporučí články podle cíle, pamatuje si údaje, jde přidat na plochu mobilu

**Recepty:** bere si je z databáze přes nový web (17 receptů). Když se nenačtou, použije záložní ukázkové recepty, takže funguje vždycky. Recepty bez kcal se do plánu dne nedávají.

---

## 🛒 Obchod (později)

* **Digitální produkty** – bez skladu a rozvozu: malý placený vstup (mini e-book, plán na 7 dní) → hlavní nabídka (online kuchařka, kurz vaření dopředu s online setkáními, e-book pro starší) → pro věrné (předplatné, komunita)
* Objednávky, platby a faktury přes FAPI (návrh) – platforma pro skutečný prodej ještě není rozhodnutá, musí být bez měsíčního poplatku
* Krabičky s jídlem zatím odložené – moc práce
* **Ukázkový obchod na Shopify** (do portfolia, nedá se v něm skutečně prodávat): vývojářský obchod 
ikys-krabicky.myshopify.com`, zdarma bez limitu. Ukázková data od Shopify smazána, zůstal Pondělní oběd (Fit / Standard / Svaly)

---

## ✅ Rozhodnutí

* **2026-09-24** – Appka se jmenuje **Jídlo od A–Z**, podtitul pro Google: „kalorická kalkulačka, jídelníček a recepty z ledničky“
* **2026-09-24** – Appka je čisté HTML/CSS/JS bez frameworku – jednoduché, běží všude
* **2026-09-26** – Appka je veřejná (GitHub Pages, Docker Hub) kvůli portfoliu. Web zůstává soukromý, dokud nebude hotový
* **2026-09-28** – Značka je **Niky's Kitchen**, „Koláč od Niky“ je jen název receptu
* **2026-09-28** – Tón: přátelský, tykání. Cílovka: ženy i muži 18+
* **2026-09-28** – Položka „Aplikace“ v menu vede zatím na živou appku, později bude appka přímo součástí webu
* **2026-09-30** – Chat slouží k brainstormingu a práci, dohody se zapisují sem do PROJEKT.md
* **2026-10-03** – **Celý web i appka budou česky i anglicky** (ne jen pro Prahu). Texty se od začátku píšou tak, aby šly snadno přeložit
* **2026-10-03** – **Jen dva jazyky** (čeština a angličtina). Další jazyky ne, zbytečně by zatížily web, blog, appku i e-shop
* **2026-10-03** – Appku starším lidem zvlášť nepřizpůsobujeme (často nemají chytrý telefon nebo appky neovládají). Pro ně spíš e-book (viz Nápady). Základní přístupnost platí pro všechny
* **2026-10-03** – **Obchod prodává digitální produkty**, ne vařená jídla (krabičky = moc práce, sklad, rozvoz). Krabičky odloženy
* **2026-10-03** – **Nejdřív malý placený produkt**, ne všechno zdarma – zdarma jen to, co přivádí lidi (blog, část receptů, základní kalkulačka)
* **2026-10-05** – **Sociální sítě spouštíme hned**: Instagram a Facebook teď, Pinterest až bude web online, TikTok později. Startovní balíček v `podklady/SOCIALNI-SITE.md`
* **2026-10-05** – **Nový web v Next.js** (mění rozhodnutí z 24. 9.): web, appka a obchod časem v jednom projektu `niky-web`, dvě jazykové verze, statický web na GitHub Pages. Starý web a appka běží dál, dokud nebude nový hotový
* **2026-10-05** – Postup po fázích: **Fáze 0** nastavení projektu → **Fáze 1** kostra a design webu → dál detaily. **Databáze a přihlášení až později**
* **2026-10-05** – Příkazy (instalace, buildy, testy) se spouštějí **jen v Dockeru**, nic se neinstaluje přímo do počítače. Práce probíhá ve fázích: nejdřív struktura, pak detaily, průběžná kontrola v prohlížeči
* **2026-10-24** – **Dvě větve na GitHubu:** `dev` = rozpracované (Claude tam nahrává průběžně), `main` = hotové a živé. Do `main` jde až na pokyn Niky („nahraj to“)
* **2026-10-24** – **Podklady jsou zálohované na GitHubu** v samostatném soukromém repozitáři `nikys-kitchen-projekt` (kniha projektu, pravidla, brainstorming, logo, maskot)
* **2026-10-25** – **Projekt je i portfolio pro práci**: má ukázat firmám, že Niky umí spravovat e-shop (platformu, analytiku, marketing). Nástroje vybíráme i podle toho, co firmy chtějí v inzerátech
* **2026-11-07** – **Jedna databáze pro web i appku** (PostgreSQL, běží v Dockeru). Recepty a články jsou uložené jen jednou, appka si je stahuje z webu. Když se nestáhnou, má záložní recepty a funguje dál
* **2026-10-25** – **Obchod bude přímo součástí webu**, ne samostatný web. Všechno na jednom místě (recepty, články, appka, obchod, newsletter) je pro lidi pohodlnější a ukazuje, že Niky umí dotáhnout celý projekt
* **2026-10-25** – **Všechno zdarma natrvalo** – žádné měsíční poplatky ani placené zkušební verze, které po měsíci začnou stát peníze
* **2026-10-25** – **Nový web bude veřejný** (repozitář i stránka na GitHub Pages, zdarma). Veřejná zůstává i appka. ~~Soukromé zůstávají podklady a starý web~~ – změněno 7. 11., všechno je veřejné (písma ze starého webu nahrazena)
* **2026-11-08** – **Postup po fázích A–E:** A opravy webu a appky → B vzhled (3 varianty pozadí, Tečka překreslená do stylu loga, vlastní ikonky, mikroanimace) → C nová appka uvnitř webu (plán den/týden/měsíc, profil s průvodcem, filtry, oblíbené, nákup na týden) → D přihlášení (avatar, historie, newsletter) → E komunita (hodnocení, sekce Od babičky)
* **2026-11-08** – **Kcal u receptů spočítané orientačně** z množství surovin (Koláč 520, ledová káva 100, limonáda 30, ginger shot 40 kcal na porci). Niky je může upravit v Admineru
* **2026-11-08** – **Ceny produktů** (podle průzkumu trhu a plánu „zdarma přivede → malá placená věc → větší nabídka“): Startovací knížka zdarma za e-mail, Týdenní plán 99 Kč, e-book Jeden základ, tři varianty 249 Kč, e-book pro starší 249 Kč, Kurz vaření dopředu 990 Kč (zaváděcí 690 Kč), Online kuchařka 129 Kč/měsíc. Krabičky v Shopify: Fit 149, Standard 159, Svaly 179 Kč za oběd
* **2026-11-08** – **Na webu jsou v obchodě všechny produkty** s obálkou, cenou, popisem a ukázkou zdarma (u plánu celý den ze skutečných receptů + PDF). Zatím „připravujeme“
* **2026-11-08** – **Ukázkový Shopify obchod má 3 typy zboží:** krabičky, digitální produkty a merch s Tečkou (magnetky, kolíčky, nálepky, sklenice na kaši, krabička na jídlo, taška). Merch jen v Shopify, ne na webu
* **2026-11-07** – **Všechny repozitáře jsou veřejné** (rozhodla Niky): nový web, appka, starý web i podklady. Hesla a soukromé soubory hlídá pojistka `.gitignore`
* **2026-11-07** – **Shopify vývojářský obchod jde do portfolia** (zdarma, bez placených aplikací). Učení „jednou Claude, podruhé Niky“: Claude udělá jednu věc, Niky tu další sama v administraci, Claude zkontroluje
* **2026-11-07** – **Persony mají přesný věk** (Petra 35, Tomáš 27, Jana 38, Kája 21, Martin 54, Pavel 41, Emma 31) a profilové fotky (Niky je doplňuje v Miru)
* **2026-11-10** – **Obchod bez štítku „Připravujeme“.** Místo „Koupit“ je u produktů formulář „Mám zájem“ (e-mail), protože produkty zatím nejsou napsané a není platební brána. Prodávat se bude až s hotovými produkty, platbou a živnostenským listem
* **2026-11-10** – **Dva kurzy:** online Kurz vaření dopředu (690 Kč, zaváděcí) a **Kurz vaření naživo** (1 290 Kč za osobu, 3 hodiny, max. 8 lidí). Oba mají místo obálky ilustraci (lektorka online / skupina vaří s lektorkou). Startovací knížka je jen v boxu s newsletterem, ne dvakrát
* **2026-11-10** – **Newsletter a „Mám zájem“ přes Make → Google tabulka** (zdarma). E-maily se ukládají do tabulky v Google účtu Niky (ne RDCUK). Rozesílat zatím z Gmailu, později třeba MailerLite
* **2026-11-10** – **Recepty se zobrazují na 1 porci**, aby to sedělo s „kcal na porci“. Tlačítky +/− se přepočítají
* **2026-11-16** – **Styl „babiččina kuchařka“:** pozadí zůstává s bylinkovým vzorem (zjemněný na 15 %, papírový list Niky nechtěla), pod nadpisy na webu tah perem, tipy a poznámky ručně psaným písmem (Caveat) na lístečku se špendlíkem. Fotky jako polaroidy připíchnuté v kuchařce (Niky se líbí). Tečka je jemně animovaná (pohupuje se, mrká, lístky se vlní). **Appka zůstává se vzorem bez papíru a bez podtržení nadpisů** (přání Niky)
* **2026-11-16** – **Obchod:** maskot obchodu je Tečka-košík. U produktů je ukázka jako rozevřená kniha (dvojstrana se skutečným receptem nebo dnem z plánu), formulář „Mám zájem“ až dole, nahoře jen tlačítko. „O mně“ má polaroid pro fotku (karikaturu Niky dodělat podle její fotky), pravidla vaření a co tu dělám
* **2026-11-17** – **Nový styl „noviny + komiks“** (web i appka): hlavička jako titulní strana novin (ročník, datum vydání, cena: zdarma), velké titulky, rubriky s linkami, novinový papír s jemným rastrem, komiksové panely s bublinami a vtipnými hláškami („Komiks dne“), tlačítka a karty s tmavou linkou a posunutým stínem. Maskot: **Tečka v komiksovém stylu** (silná linka, ručičky, velké oči, rastr) + nový parťák **Vařečka**. Tenká Tečka zálohovaná v `assets/maskot/linka/`. Návrh v `podklady/navrhy/komiks-noviny.html`
* **2026-12-27** – **Hra „Tečka vaří“** jako samostatný projekt (na stejné adrese github.io jako web a appka, takže sdílí nákupní seznam). Herní engine Phaser 4 (open source, zdarma), TypeScript a Vite, vše v Dockeru. **Barvy a styl webu** (noviny + komiks), ne bordó/fialová. Kód píše Claude, vede Niky krok za krokem a rozhodujeme spolu. První minihra **Hrnec**, pak Žravá kulička a Trh. Kód psát přehledně a udržitelně (texty a barvy na jednom místě, jeden soubor = jedna věc). Hra bude mít **veřejný repozitář na GitHubu** (souhlas Niky)
* **2027-01-02** – **Administrace obsahu (Payload)** jako druhá varianta vedle databáze v Admineru: recepty, články a fotky se přidávají, upravují a mažou ve formulářích bez kódu, česky i anglicky. Koncepty (rozepsané není vidět) a historie verzí (chybu jde vrátit). Účty týmu s rolemi **admin** a **redaktor**, hesla zašifrovaná, po 5 špatných pokusech se účet zamkne. Do portfolia **oba způsoby**: lokálně v Dockeru (vývoj, data u Niky) a v cloudu (Vercel + Neon, dostupné odkudkoli). Přihlášení má Payload vlastní, Better Auth kvůli tomu není potřeba. Čistý nový projekt, starý payload-app na ploše je jiný projekt a zůstává (rozhodnutí Niky 2027-01-02)
* **2026-12-27** – **Přihlášení:** v appce zůstává Supabase. Auth.js ne (od září 2025 jen v údržbě). Až bude mít hra vlastní server (Node.js + SQLite), postavíme přihlášení přes **Better Auth** (nástupce Auth.js) a naučíme se, jak funguje
* **2026-12-26** – **Hlavička webu souměrně:** název a podtitul přesně uprostřed stránky, logo NK vlevo i vpravo. Na mobilu jedno logo nad názvem. Menu v zelené liště zůstává zarovnané vlevo
* **2026-10-03** – Design musí být **responzivní** (mobil, tablet, počítač)
* **2026-10-03** – Web má být **co nejpřívětivější pro co nejvíc lidí, nikoho nevynechat** (jazyk, zrak, věk, zdraví, peníze, čas, technika)
* **2026-10-03** – Vizuální podklady a brainstorming žijí v Miru a ve složce `podklady/`; průběžně se aktualizují podle dohod

---

## 📋 Úkoly

Seřazené podle doporučeného pořadí.

**Sociální sítě:**
* [ ] Vybrat název účtu a založit Instagram + stránku na Facebooku (Niky)
* [ ] Prvních 14 dní podle plánu v `podklady/SOCIALNI-SITE.md`

**Nový web v Next.js (`niky-web`):**
* [x] **Fáze 0:** nastavení projektu – instalace, Docker, struktura stránek, čeština a angličtina, barvy a písma, logo, prázdné stránky (2026-10-05)
* [x] **Fáze 1 (první verze):** 17 receptů (6 slaných, 5 sladkých, 6 nápojů) a 6 článků česky i anglicky, propojené mezi sebou; paleta šalvěj/med/terakota; Tečka na úvodu, v kartách, na 404 a v patičce; přepočet porcí; fotky ve WebP (2026-10-05)
* [ ] Doladit podle moodboardu ve Figmě
* [ ] Niky zkontroluje ukázkové recepty (množství, postup, kcal) a doplní kcal u Koláče, ledové kávy, limonády a ginger shotu
* [ ] Skutečné fotky místo AI ilustrací u Koláče
* [x] Repozitář na GitHubu `nikys-kitchen-web` (soukromý) – založen a nahrán (2026-10-24)
* [x] SEO základ: mapa webu, data receptů pro Google (čas, kcal, suroviny), propojení CZ/EN, náhledy při sdílení (2026-11-09)
* [x] Stránky: prohlášení o přístupnosti, ochrana soukromí, odkazy v patičce (2026-11-09)
* [x] Recept jde vytisknout nebo uložit jako PDF (2026-11-09)
* [ ] Doplnit kontakt na ochranu soukromí a přístupnost (e-mail značky) – newsletter už běží, takže co nejdřív
* [x] Newsletter a „Mám zájem“ zapisují do Google tabulky **„Niky's Kitchen – newsletter a zájem“** (list Přihlášky) v Disku 4613nikola@gmail.com; scénář v Make „Niky's Kitchen – newsletter a Mám zájem“ (2026-11-10)
* [x] Fotky ke všem receptům: ilustrační fotky s volnou licencí (Openverse/Flickr), autor a licence pod fotkou. Časem nahradit vlastními (2026-11-12)
* [x] **Fáze B – nový vzhled** na webu i v appce: pozadí A (bylinková šalvěj), nová Tečka v tenké lince (14 podob, původní v `assets/maskot/puvodni`), 29 vlastních ikonek, karta receptu jako polaroid s barvou kategorie, avatary v profilu appky, animace 3 (Tečka → dort) a 4 (odškrtnutí) (2026-11-12)
* [x] Case study v hlavním README podkladů + GIFy animací v README webu a appky (2026-11-16)
* [x] **Úpravy vzhledu webu:** nadpisy bez podtržení, logo a menu vlevo, tlačítka při najetí jasně mění barvu, menší úvodní písmeno, tmavý text na zelených plochách, víc mezer mezi sekcemi (2026-11-23, online)
* [x] **Recepty a kartičky:** na kartičce alergeny, štítky Fit / Normal / Svaly a komiksová bublina při najetí; filtry kategorií jako velké ikonky; našeptávač ve vyhledávání; detail receptu jako štítek a novinové výstřižky, velká tlačítka + a −, **náročnost** (1–3 vařečky) a **Pro koho to je** (2026-11-23, online)
* [x] **Dávka 3 – články, newsletter, O mně, FAQ:** články s filtrem Vše / Fit / Normal / Svaly a souměrnou mřížkou 3+3; pod každým článkem 3 doporučené články a newsletter; newsletter box s otázkou v nadpisu, „zdarma“ zeleně a tučně a výhodami v odrážkách (na úvodu, v obchodě, pod články); „Kdo je Niky“ na úvodu s polaroidem; FAQ přes celou šířku s ikonou ? a +/− (2026-11-24, online)
* [x] **Účty v appce online** (2026-11-24): přihlášení **6místným kódem z e-mailu** (bez hesla, e-maily přes Brevo), data v Supabase (EU), Správa účtu (stáhnout / smazat), Ochrana soukromí na webu i v appce
* [x] **Kolo úprav 24. 11. (web, online):** obchod – produkt bez štítku, cena v boxu, knížka jde **prolistovat** (3 dvojstrany) a obálka je klikací; fotky k 9 novým receptům (volné licence); v receptu **Přidat do nákupu v appce**, Zpět do appky, náročnost jako **obličej**, zvýrazněný čas a teplota v krocích, **Mohlo by ti chutnat** + vždy 3 články; Články – barevné filtry Fit/Normal/Svaly, **hashtagy**, Tečka podle tématu, „Číst článek →“; filtry receptů jako velká tlačítka; karta Od babičky na stránce Recepty; hlavička se vzduchem; vlastní ikonky místo emoji; kontrast hlídaný výpočtem
* [x] **Kolo úprav 24. 11. (appka, online):** vlastní ikonky místo všech emoji, **fotky receptů** v týdnu, Můj den i Receptech, štítky kcal / min / bílkoviny, recepty se otevírají na nové kartě, nápadné rámečky s informacemi, **Jak sbírat razítka ve 4 krocích**, vínový zámek, sklenice vody jdou klikat, avatar a kcal v záložce Profil, Ochrana soukromí v dlaždicích
* [x] **Další úpravy 24. 11. (online):** appka – Dnes zatím v profilu (% kcal, bílkovin a pití + co dál), Mám uvařeno i bez účtu, nákup po odděleních s Vytisknout/Stáhnout, rámečky ve stylu alergenů, číslo verze souborů (konec staré verze v prohlížeči); web – ikonka činnosti u kroků receptu, menu zarovnané s logem
* [ ] **CRM pro účty** (rozhodnuto 2026-12-02 – všech 7 nápadů):
  * [x] Krok 1 postaven (na větvi, čeká na SQL v Supabase): **přehled uživatelů** (registrace, poslední přihlášení, cíl, jídelníček, uvařená jídla, hrnce, sbírka, oblíbené, souhlas), **statistiky** (noví, aktivní, cíle, průměrné hodnocení), **nejoblíbenější a nejvařenější recepty**, **segmenty** (Fit/Normal/Svaly, vege, bez lepku/mléka, noví, nevaří 14+ dní), **zpětná vazba** v appce (srdíčka + komentář), **evidence GDPR**, **souhlas s tipy e-mailem** v účtu (zvlášť od registrace)
  * [ ] Niky: spustit `supabase/crm.sql` v Supabase → Claude pustí ven
  * [ ] Krok 2: **uvítací e-maily** (den 0, 3, 7) a **připomínka „dlouho jsi nevařil/a“** přes Brevo – jen se souhlasem
* [ ] **Hra Tečka vaří** – online: https://4613nikola-oss.github.io/nikys-kitchen-hra/
  * [x] Krok 1 – úvod: noviny, Tečka v okénku (dá se na ni ťukat, hlášky, točení), padající suroviny, menu miniher (2026-12-27)
  * [x] Krok 2 – hratelný **Hrnec**: recept, přetáhnout i ťuknout, 0–3 hvězdy (2026-12-27)
  * [x] **Hrnec se šuplíky** (rozhodnutí Niky 2026-12-28 – pás k vaření nesedí; hotovo a Niky se líbí): suroviny vykukují ze šuplíků a skříněk kuchyňské linky, ťukneš na ty z receptu, než se schovají; ke konci rychleji. Srdíčka, kombo, překypění, efekty, návod a tipy zůstávají
  * [x] **Komiksové názvy miniher** (rozhodnutí Niky 2026-12-28): Hrnec = **Žbluňk!**, Žonglování = **Chňap!**, Žravá kulička = **Mňam!**, Trh = **Cink!** (anglicky Plop!, Snap!, Yum!, Ka-ching!)
  * [ ] **Nová minihra Chňap!** (dřív Žonglování, rozhodnutí Niky 2026-12-28): Tečka vyhazuje suroviny do vzduchu, chytáš ty z receptu, než spadnou; zkažené a nepatřící necháš spadnout. Dvě suroviny naráz letí od sebe. **Na mobilu ťukáš, na počítači chytáš do misky** (myš nebo šipky – rozhodnutí Niky 2026-12-28, myší se na letící věci kliká špatně). Postaveno, čeká na vyzkoušení od Niky
  * [ ] **Delší hry se třemi chody** (rozhodnutí Niky 2026-12-29 – hry zhruba dvakrát delší a v některé fázi se mají změnit). Mezi chody přestávka „2. CHOD“, za hotový chod hvězda a srdíčko zpátky. Postaveno, čeká na vyzkoušení od Niky:
    * **Chňap!** (asi 3 min): ovocný salát → **zeleninový salát, kde se pravidla otočí** (chytá se zelenina, ovoce je chyták) → smoothie na rychlost se **zlatými surovinami** za bonus
    * **Žbluňk!** (asi 2,5 min): zeleninová polévka → **omeleta s tajným receptem** (ukáže se jen na 4 s, pak si ho musíš pamatovat) → zeleninová pizza na rychlost se zlatými surovinami
  * [ ] Pak obě hry **pustit ven** (až Niky řekne) – Niky pošle odkaz mailem
  * [ ] **Mňam!** = Tečka-housenka (rozhodnutí 2026-12-28): kutálíš Tečku po ubrusu, sbíráš ovoce do smoothie, za ní se táhne vláček surovin, nesmíš se kousnout do ocasu. Na mobilu se řídí **tahem prstu** (nemusíš ho zvedat), na počítači šipkami nebo WASD. **Postaveno, čeká na vyzkoušení od Niky** – tři chody (asi 2,5 min): ovocné smoothie → **salát se slánkami** (do slánky nesmíš narazit, HEPČÍ!) → zelené smoothie na rychlost se zlatými surovinami. **Bludiště s mouchami** bude samostatná hra později (pracovně **Bzzz!**)
  * [ ] **Aha!** = pexeso (rozhodnutí Niky 2026-12-29): páruje se obrázek suroviny s krátkou pravdivou informací (citron ↔ hodně vitaminu C, sýr ↔ vápník…); po nalezení páru okno „AHA!“ s celou informací. Fakta jednoduchá, bez zdravotních slibů. **Postaveno, čeká na vyzkoušení od Niky** – bez srdíček (kdo fakt nezná, nemá být trestaný), hraje se na čas; tři chody (asi 3 min): ovoce (na začátku se dá nakouknout) → do salátu (víc karet) → velký mix (Tečka občas prohodí dvě zakryté karty). Jde hrát i šipkami a Enterem
  * [x] **Menu her ve dvou řadách po třech** s většími dlaždicemi (přání Niky 2026-12-29); zamčená hra je růžová s červeným BRZY, hra pod myší zezelená. Hlavička je výš, přepínač jazyka je vedle titulku
  * [ ] **Šestá hra Křup!** (2026-12-29, Niky chtěla šest her; zatím v menu jako BRZY): skládáš talíř podle objednávky Tečky (čtvrtky zelenina / bílkovina / příloha). **Postaveno, čeká na vyzkoušení od Niky** (2026-12-30): na prkénku se objeví jídlo, ťukneš na část talíře, kam patří (půlka zelenina a ovoce, čtvrtka bílkoviny, čtvrtka příloha), a co se už nevejde, odložíš. Špatná nebo plná část stojí srdíčko a Tečka řekne, kam to patřilo. Tři chody (asi 3 min): oběd → talíř pro sportovce (dvakrát víc kousků) → rychlá večeře se zlatými kousky. Nové obrázky: chleba, rýže, brambora, těstoviny, kuře, ryba, fazole. Aby bylo hned jasné, kdy odložit (připomínka Niky 2026-12-30): na plné části svítí razítko PLNO!, v prvním chodu bliká tlačítko Odložit a Tečka poprvé vysvětlí, že na plnou část už nic nepatří (stojí srdíčko a body)
  * [ ] **Cink!** (rozhodnutí Niky 2026-12-29): trh s peněženkou + sezónní trh + **pěstování a směna** – na záhonku něco vypěstuješ a na trhu to vyměníš nebo prodáš a koupíš, co je na seznamu. **Postaveno, čeká na vyzkoušení od Niky** (2026-12-30) – na třech stáncích se střídá zboží s cenou, kupuješ jen to, co je na seznamu, a hlídáš, aby ti vystačily peníze. Bez srdíček, hraje se na čas; tři chody (asi 3 min): nákup → letní trh (zboží **z farmy** je levnější a za bonus, **dovoz** dražší) → směna (místo mincí platíš mrkví a rajčaty ze záhonku). Na počítači jde hrát i klávesami 1, 2, 3 nebo šipkami. Ceny jsou srozumitelnější (připomínka Niky 2026-12-30): na cedulce je nápis CENA, při koupi letí „−2 mince“ do peněženky a Tečka hned na začátku řekne, ať kupuješ co nejlevněji (ušetřené mince = body navíc). Ve směně je úroda na výměnu ve výrazném rámečku a cedulka u zboží, na které nemáš, vybledne (připomínka Niky 2026-12-30)
  * [x] **Tečka se na kartách her proměňuje** ve věc z té hry a zase zpátky (2026-12-29): Žbluňk! hrnec, Chňap! miska, Mňam! Tečka, co se olizuje (přání Niky 2026-12-30, dřív housenka), Aha! žárovka, Cink! mince, Křup! talíř, Fakt?! lupa, Šust! květináč, Haló! zvonek (místo dřívějšího nápadu s parťáky Vykřičníkem a Čárkou). Nakonec jen proměny, bez obyčejné Tečky – kresby zjednodušené, ale tak, aby šlo poznat, co to je. V menu je devět her (3 × 3), hrát se dá všech devět. Kdo má v telefonu nebo počítači vypnuté animace, vidí jen proměnu bez pohybu. Čeká na názor Niky
  * [x] Mrkev překreslená, ať nevypadá jako kladívko nebo hůl (připomínka Niky 2026-12-29)
  * [ ] **Administrace her** (úpravy textů, receptů chodů, faktů do Aha!, obtížnosti) – až se serverem a přihlášením (rozhodnutí Niky 2026-12-29)
  * [ ] **Fakt?!** = pravda, nebo ne (nápad Niky 2026-12-29). **Postaveno, čeká na vyzkoušení od Niky** (2026-12-30): Tečka ukáže kartu s výrokem o jídle („Mrkev roste pod zemí.“), odpovídá se tlačítkem PRAVDA / NEPRAVDA, odsunutím karty doprava či doleva nebo šipkami. Po odpovědi Tečka vysvětlí, jak to je. Bez srdíček – karty, které hráč neví, se brzy vrátí, takže se to naučí. Tři chody (asi 3 min): ze zahrady → mýty → bleskovka (na kartu 6 sekund, za rychlou odpověď body navíc). 25 faktů, jednoduché a bez zdravotních slibů. Po odpovědi razítko hodnotí tvoji odpověď (SPRÁVNĚ! / VEDLE!) a pod výrokem je „Je to pravda.“ nebo „Není to pravda.“ (připomínka Niky 2026-12-30 – razítko PRAVDA! u odpovědi NEPRAVDA mátlo). Aby se vysvětlení dalo v klidu přečíst (nápad Niky 2026-12-30): během vysvětlení čas stojí; u chyby nebo faktu, který hráč vidí poprvé, hra počká na ťuknutí; fakty, které už zná a odpoví správně, jdou dál samy (hra si je pamatuje v prohlížeči)
  * [ ] **Šust!** = farmaření (nápad Niky 2026-12-29). **Postaveno, čeká na vyzkoušení od Niky** (2026-12-30): šest záhonků, ťuknutím zasadíš, co ze sklizně chybí, zaliješ žíznící rostlinku (kapka), odeženeš slimáka a sklidíš zralou úrodu, než shnije. Bez srdíček, hraje se na čas; tři chody (asi 3,5 min): jaro → léto (víc plodin, rychlejší žízeň, hodně slimáků) → **sucho** – žízní skoro všechno a konev stačí jen na 4 zalití, pak ji musíš natočit u studny (chvilku to trvá, na počítači mezerník). Těžší konec a novinka v posledním chodu podle připomínky Niky 2026-12-30 („je to jednoduché“)
  * [ ] **Haló!** = objednávky od lidí (nápad Niky 2026-12-29). **Postaveno, čeká na vyzkoušení od Niky** (2026-12-31): Tečkino bistro – k pultu chodí zákazníci (různí lidé, pokaždé jiní) s objednávkou v bublině. Ťukáním na regál nandáš jídlo na podnos, ťuknutím na zákazníka mu ho podáš; spleteš-li se, podnos vysypeš. Každý má proužek trpělivosti – kdo se nedočká, odejde. Bez srdíček, hraje se na čas; tři chody (asi 3,5 min): snídaně (objednávka namalovaná) → telefon (zvoní „Haló!“ a objednávka je jen napsaná) → **přání** (zákazník chce třeba „zeleninu a bílkovinu“ a co to bude, vybereš sama; při chybě Tečka řekne, co je co – ryba = bílkovina…). Na počítači klávesy 1–6, Q W E a X
  * [ ] **Tečka v okénku menu tematicky oblečená** a po ťuknutí dělá věci k tématu (přání Niky 2026-12-29, zatím odloženo – nejdřív hry)
  * Pořadí (upraveno 2026-12-29 – Niky chce nejdřív další hry): chody → Mňam! → Aha! → Cink! → pustit ven → další hry z nápadů
  * [x] Hrnec těžší (přání Niky, 2026-12-28): ~~pás~~ (nahrazen šuplíky), který ke konci hodně zrychlí, **3 srdíčka**, kombo, suroviny se kazí až na pásu (sekundu předem se třesou, v ruce se nekazí), **hrnec překypí** → ťuknout na Tečku (poklička), komiksové efekty (ŠPLÍCH!, kapky, záblesk), **návod jen napoprvé** (pak přes „?“), na konci **co se pokazilo a tip**
  * [x] Na mobilu a tabletu svižnější šuplíky (o 20 %, prstem se ťuká rychleji než myší) (2026-12-28)
  * [ ] Další pasti (slánka), zvuky (+ citoslovce místo zvuku už jsou), tajný recept jako titulní strana novin
  * [x] **Hra online na GitHub Pages** (2026-12-28): po nahrání do `main` se sama zkontroluje, otestuje a zveřejní; rozpracované hry jsou v menu jako BRZY
  * [x] Hra vyplní celé okno na mobilu, tabletu i širokém monitoru, nic se neořízne (připomínka Niky 2026-12-28)
  * [ ] **Server** (žebříček, ukládání postupu, přihlášení přes Better Auth) až budou hry hotové (rozhodnutí Niky 2026-12-28)
* [ ] **Pozvánky do účtu** (rozhodnutí Niky 2026-12-28): Niky přidá člověka (tester, zákazník kurzu nebo kuchařky), tomu přijde e-mail s odkazem, který ho rovnou přihlásí – **bez hesla**, příště se přihlašuje kódem jako ostatní. Potřebuje kousek serveru (tajný klíč správce nesmí být v prohlížeči) → postavit spolu se serverem hry. Pozn.: přihlášení kódem se zadává jen jednou na zařízení, pak zůstaneš přihlášená
* [ ] **Rohlík/Košík:** vyhledávání nenachází produkty – Niky pošle adresu z vyhledání na rohlik.cz a kosik.cz, Claude opraví
* [x] **Hrnec místo razítek** (2026-12-02, online): za uvařené jídlo ilustrace suroviny do hrnce, 5 surovin = plný hrnec = odemčený recept do sbírky (zatím recept, který jsi ještě nevařila; až budou recepty od babičky, odemknou se přednostně ty), Tečka se mění podle plných hrnců (1 vaří, 3 slaví, 6 dort). Brzdy: jen dnešní jídla z plánu, každé jen jednou. Razítka za den, týden a malou změnu zrušena, malá změna zůstává jako tip
* [ ] **Fotky ke krokům receptů:** vlastní fotky od Niky (nejlepší), nebo AI ilustrace s poznámkou
* [ ] Fotky ještě chybí u 3 receptů (chilli sin carne, cizrnové kari, pohanková kaše) – volné fotky nesedly (maso u vege receptu); ideálně vlastní fotky
* [x] **Delší články** (6 článků, česky i anglicky): zhruba dvakrát delší, rámeček „Víš, že…?“ se zdrojem (WHO, ACSM, USDA, odborné studie), „Vyzkoušej hned“, recepty a články přímo v textu, celý text vidět hned (2026-11-24, online). **Niky:** přečíst a případně upravit tón
* [x] **Kolo úprav 24. 11. večer (online):** hero na úvodu, Komiks dne s různými bublinami, hlavičky rubrik s čísly, ikonky u kroků receptu, puntíky náročnosti, rámeček „Chystáš se to uvařit?“; appka – sekce v Profilu jako barevné šuplíky s náhledy, tužka na avataru, razítka jako ilustrace surovin, kroužky splnění měnící barvu, Můj den s komiksem
* [ ] **Niky:** zkontrolovat náročnost a Fit / Normal / Svaly u 17 receptů (Claude je předvyplnil orientačně podle kcal, času a surovin)
* [ ] Obálky produktů a merch v Shopify překreslit do nové Tečky
* [x] Startovací knížka (dárek za newsletter): 12 stran A5, česky i anglicky, 7 receptů do 15 minut, talíř, nákupní seznam, tipy od Tečky, místo na poznámky. Stáhne se hned po přihlášení k newsletteru (2026-11-10)
* [ ] Až bude web online s novými stránkami: přidat ho do Google Search Console a odeslat mapu webu (sitemap.xml)
* [ ] Před spuštěním newsletteru nebo obchodu nechat ochranu soukromí zkontrolovat (nejde o právní radu)
* [x] **Databáze:** recepty a články jsou v jedné databázi, web i appka si je berou odtud; připravené tabulky pro newsletter a obchod (2026-11-07)
* [x] Kcal u Koláče, ledové kávy, limonády a ginger shotu – spočítané orientačně (2026-11-08)

**Fáze A – opravy (2026-11-08):**
* [x] Web: filtry receptů (kategorie, štítky, bez alergenu), hledání s překlepy a nabídkou podobných, „Načíst další“, kcal i při změně porcí, alergeny žlutě s trojúhelníkem, varianty jako karty po dnech
* [x] Appka: celá karta klikací, kontrastní tlačítka, chytré hledání, odkaz zpět na web, tipy na obchod
* [ ] Niky: fotky jídel podle připraveného promptu, příběh pro O mně, recepty od babičky
* [ ] Později: appka uvnitř webu, obchod, přihlášení, databáze na internetu pro newsletter a objednávky

**Appka – nápady, které se nesmí ztratit (sepsáno 19. 11. z podkladů):**
* [x] **Fáze C – Můj týden:** přepínač Den / Týden, 7 dní, obědy a večeře se opakují po 3 dnech (vaří se dopředu), snídaně a svačiny se střídají (2026-11-19)
* [x] **Můj měsíc:** třetí přepínač Měsíc = 4 týdny za sebou (každý jiný), nákup vždy jen po týdnech, tlačítko 🔄 Jiný recept u každého jídla v týdnu i měsíci (oběd/večeře se vymění na celé 3 dny), u dnů datum; když je receptů málo, appka upozorní, že se opakují (2026-11-22)
* [x] **Nákup na celý týden** jedním tlačítkem + **odhad ceny** (orientační ceny běžného balení) (2026-11-19)
* [x] **„Kup hotové“ bez vypisování:** u každé položky R (Rohlík) a K (Košík) – rovnou ji vyhledá, + „Zkopírovat seznam“ a „Sdílet“ (2026-11-19). Přímé vložení do košíku zákazníka jde jen se spoluprací s Rohlíkem/Košíkem → nápad na později
* [x] **Průvodce prvním spuštěním** (3 kroky) (2026-11-19)
* [x] **Oblíbené recepty:** srdíčko u receptu + filtr Oblíbené (2026-11-19)
* [x] **Pitný režim, bílkoviny, jídelníček:** v Můj den sklenice vody s cílem podle profilu (ženy 7, muži 8, při vysoké aktivitě +1; orientačně podle EFSA), bílkoviny u receptů na webu i v appce a v plánu dne „~X z Y g“ (cíl 1,4 / 1,0 / 1,8 g na kg podle cíle); v Profilu volby Vegetariánsky, Bez lepku, Bez mléka – plán pak nabízí jen vhodná jídla; filtr 🥕 Vege v Receptech. Vegan zatím ne (2026-11-23, online)
* [x] **9 nových ukázkových receptů** (web i appka, česky i anglicky): tvarohové lívance, chilli sin carne, losos s bramborem, kuřecí wrap, hummus, shakshuka, chia puding, cizrnové kari, banánový shake s tvarohem. Bez fotek (zatím Tečka). Celkem 26 receptů, 22 vegetariánských (2026-11-23, online)
* [ ] **Niky:** zkontrolovat bílkoviny a kcal (orientačně spočítané) a vyzkoušet nové recepty; doplnit fotky
* [x] **3 snídaně bez mléka a lepku:** pohanková kaše s jablkem, tofu míchanice, pečené batáty s vejcem (ukázkové, bez fotek). Celkem 29 receptů (2026-11-24, online)
* [x] **Motivace:** tlačítko „Uvařeno“ u jídel v Můj den; razítka za uvařený recept 🍳, splněný den 📅, splněný týden 🗓️ (stačí 5 dní ze 7) a malou změnu 🌱; **Moje kuchařka** v Profilu, kde se Tečka mění podle počtu razítek (5 = vaří, 15 = slaví, 30 = dort); **malá změna týdne** (12 úkolů dokola, jde přeskočit). Bez trestů, razítka nemizí (2026-11-23, online)
* [ ] Dokreslit Tečku s kuchařskou čepicí (případně místo „slaví“ u 15 razítek)
* [ ] **Fáze D – registrace a přihlášení** přes **Supabase** (projekt založen 2026-11-23, Evropa). Rozhodnuto: appka funguje i bez účtu; přihlášení **e-mailem s odkazem, bez hesla** (Google později); do účtu se ukládá profil, avatar, oblíbené, razítka, nákup, lednička (pití ne). **Jen s účtem:** Moje kuchařka a razítka (vč. malé změny týdne) + data na všech zařízeních. Týden, Měsíc a Oblíbené zůstávají pro všechny. Kdo razítka už má, nic mu nezmizí. Tlačítka Stáhnout moje data / Odhlásit / Smazat účet. **Postaveno na větvi, čeká na:** Niky spustí SQL v Supabase a nastaví adresy → test → pak ven. Text Ochrany soukromí pro účty je napsaný (web, větev `ucty`, česky i anglicky; vyjde spolu s účty) – doporučeno nechat zkontrolovat někým znalým GDPR
* [ ] **Připomínka: SMTP klíč v Brevo (posílá přihlašovací e-maily appky) vyprší 24. 11. 2027** – před tím vygenerovat nový a vložit do Supabase (Authentication → Emails → SMTP). Klíč vyprší i po 90 dnech bez použití
* [ ] **Fáze E – komunita** (rozhodnuto 2026-11-24, staví se až s účty):
  * **Hodnocení:** žádné hvězdičky, jen „Uvařeno“ a „❤️ Chutnalo“; jen přihlášení, 1× na recept; „Uvařeno“ v appce se započítá; čísla až od 3 hlasů, do té doby „Buď první, kdo to uvaří“
  * **Komentáře:** zatím ne (moderování)
  * **Od babičky:** [x] kostra rubriky na webu (stránka, štítek a Příběh receptu, 2026-11-24, online) → [ ] **Niky doplní své recepty od babičky s příběhem** → [ ] později formulář pro čtenáře se schvalováním (souhlas se zveřejněním, jen křestní jméno, štítek „Od čtenáře“)

**Shopify – ukázkový obchod do portfolia** (úkoly i návody jsou v E-commerce akademii, modul 16):
* [x] Smazat 17 ukázkových produktů od Shopify, opravit překlep „obět“ → „oběd“ (2026-11-07)
* [ ] Přejmenovat obchod (doporučení: **Niky's Kitchen**), měna CZK, země Česko, časové pásmo Praha – Niky v Nastavení
* [x] Digitální produkty (6) a merch (6) s obrázky, ceny krabiček, digitální bez dopravy (2026-11-08)
* [ ] Obědy úterý až pátek (Niky sama podle pondělního vzoru). Claudovy omylem založené obědy jsou archivované – po svých je smazat
* [x] Kurz vaření naživo, nová ilustrace online kurzu, chytré kolekce Digitální produkty / Kurzy vaření / Merch s Tečkou, slevový kód VITEJ10 (1× na zákazníka), testovací objednávka #1001 (2026-11-12)
* [ ] Vyřídit objednávku #1001 (Niky) – lekce v Notionu „Shopify pro Niky's Kitchen“ a modul 17 v akademii
* [ ] Kolekce, slevový kód VITEJ10, testovací objednávka a její vyřízení
* [ ] Téma obchodu na GitHub (repozitář `nikys-kitchen-shopify`)
* [ ] Case study do portfolia (web, appka, databáze, Shopify)

**Persony a výzkum:**
* [x] Přesný věk u všech person (Miro i PERSONY.md) a místo na fotky v Miru (2026-11-07)
* [ ] Niky doplní fotky person v Miru (Upload → hledání obrázků, Unsplash zdarma)

**Starý web a appka:**

1. [ ] **Články:** na stránku Články dát skutečné články místo vymyšlených
2. [ ] **Recepty:** opravit useknutý recept, zprovoznit přepočet porcí, vložit ledovou kávu a okurkovou limonádu do Nápojů
3. [ ] **Domů:** vyřešit úvodní video (chybí) a nahradit nepravdivá hodnocení
4. [ ] **Rychlost:** zmenšit fotky (2–3,5 MB → WebP kolem 200 kB)
5. [ ] **Appka do webu:** vložit Jídlo od A–Z jako sekci webu
6. [ ] **Recepty s kcal:** u každého receptu kcal na porci → přenést do appky místo ukázkových
7. [x] **Web online:** hotovo – online je nový web (2026-11-07)
8. [x] **Newsletter:** formulář na webu v obchodě, ukládá do Google tabulky přes Make (2026-11-10). Sociální sítě zatím ne
9. [ ] **Anglická verze celého webu a appky** (texty připravovat na překlad už od teď)

**Hotovo:**
* [x] **Nový web je online** na https://4613nikola-oss.github.io/nikys-kitchen-web/ (zdarma přes GitHub Pages); appka si z něj bere recepty z databáze (2026-11-07)
* [x] Zabezpečení GitHubu: pojistka proti nahrání hesel ve všech repozitářích, u veřejné appky zapnutá ochrana Secret Protection + Push protection, podklady zálohované v soukromém repozitáři (2026-10-24)
* [x] Appka upozorní, když se údaje neukládají (anonymní okno); v hlavičce značka Niky's Kitchen (2026-10-03)
* [x] Appka na GitHubu, v Dockeru a veřejně online (2026-09-26)
* [x] Web v Cursoru a na GitHubu, oprava chyby, která vypínala JavaScript (2026-09-26)
* [x] Web sjednocený: menu, název, tykání, chybějící styly (2026-09-28)

---

## 💡 Nápady (zatím nerozhodnuté)


* Týdenní jídelníček místo jednoho dne + nákupní seznam na týden (appka)
* Kcal štítek u každého receptu a přepočet „kolik z toho sníst“ na webu
* ~~Jeden společný soubor receptů pro web, appku i e-shop~~ → hotovo jako databáze (2026-11-07)
* **Merch pro skutečný obchod** (sklenice, tašky s Tečkou) – až budou fanoušci; fyzické zboží = sklad, balení, rozbité sklo, poštovné
* **Cenové schody:** zdarma (recepty, články, appka, newsletter) → dárek za newsletter (startovací knížka 7 receptů + sleva 10 %) → malý placený produkt (týdenní plán PDF) → větší nabídka (e-kuchařka, kurz, prémiová appka). Newsletter jednou za 14 dní
* **Dotazník** k ověření person (Google Forms, 8–10 otázek)
* **Jedna výrazná barva navíc** do palety (šafránová / citrusová žlutá) jen na ~10 % plochy: štítky, sladká tečka, jedno hlavní tlačítko
* **Případová studie (case study)** projektu do portfolia: problém → výzkum → rozhodnutí → design → výsledek se screenshoty → co ses naučila
* Na skutečný prodej bude potřeba **živnostenský list**
* Bílkoviny u receptů, pitný režim, filtr pro vegetariány (appka)
* Recepty s daty pro Google (čas, kcal přímo ve výsledcích hledání)
* **E-book pro starší a jejich blízké:** PDF i tisk, koupit v e-shopu nebo darovat (třeba rodičům). Časté potíže, jejich příčiny a jak řešit příčinu, ne jen následky; nemoci, které trápí starší lidi. Zdravotní obsah zkontroluje odborník. Mohl by být první placený produkt
* **Maskot značky** – vlastní postavička, která se objeví na webu, v appce, v obchodě i v GIFech na sítích (vítá, počítá, vaří, utěšuje při chybě, slaví). Koncepty: **Tečka** (sladká tečka se šalvějovým lístkem) a **Kastrolek**. Niky se líbí Tečka s nápadem, že se **promění v předmět** (talíř, koláč, vidlička…), lístek a oči zůstávají. Soubory v `podklady/maskot/`, náhled v Miru (rám 27)
* **Plán sociálních sítí a reklamy** (návrh v Miru, rámy 28 a 29): Instagram, Pinterest, Facebook, později TikTok, e-mail a nálepky Tečky na GIPHY; šablony karuselu a krátkého videa; reklama až s prvním placeným produktem, malý test 1–3 tis. Kč
* *(odloženo)* **Niky's krabičky** jako název e-shopu s krabičkami, tři varianty FIT / STANDARD / SVALY (= hubnout / udržet / nabrat), logo NK a heslo „Zdravě a chutně“
* **Brainstorming appky – otevřené otázky (2026-11-22, větev `brainstorming-appka`):**
  1. ~~**Plán na měsíc**~~ → rozhodnuto a hotovo (4 týdny, nákup po týdnech, 🔄 Jiný recept), viz Úkoly
  2. ~~**Motivace a razítka**~~ → rozhodnuto a hotovo, viz Úkoly
  3. ~~**Pitný režim, bílkoviny, vegetariáni**~~ → rozhodnuto a hotovo, viz Úkoly
  4. **Registrace (Fáze D)** → ✅ rozhodnuto, ⏳ **rozpracováno** (čeká na SQL a nastavení v Supabase), viz Úkoly
  5. **Komunita (Fáze E)** → ✅ rozhodnuto, ⏳ čeká na účty (kostra Od babičky hotová), viz Úkoly
* **Další minihry Tečky** (návrhy 2026-12-29, Claude doporučuje Křup! a Šup!): **Křup!** – skládáš talíř podle objednávky Tečky (čtvrtky zelenina / bílkovina / příloha; vybraná jako šestá hra); **Šup!** – skládáš nákup do ledničky (co kam patří), jako skládačka; **Bublá!** – hlídáš čtyři hrnce na plotně (zamíchat, ubrat oheň, přisolit); **Hm?** – hádáš jídlo podle odkrývaných surovin, odkaz na recept; **Cvak!** – fotíš na trhu jen sezónní ovoce a zeleninu; **Hop!** – Tečka skáče po pultu a uhýbá kapkám oleje; **Pssst!** – kořeníš jídlo na otáčejícím se talíři ve správnou chvíli
* **Štítná žláza:** lidé po jejím odstranění často řeší přibírání (v průměru asi +2 kg) – téma pro článek a pro upozornění v kalkulačce

---

## 🔗 Odkazy

* Podklady ve složce `podklady/`: `DASHBOARD.md` (rozcestník a stav), `BRAINSTORMING.md` (průzkum, věda, konkurence, návrhy), `SITEMAP.md`, `PERSONY.md`, `FLOW.md`
* Logo **Niky's krabičky** ve vektoru: `podklady/logo/` (logo-novy, logo-nalepka, logo-ikona-NK – SVG i PNG; logo-vektor-podle-originalu = věrná kopie)
* Vizuální mapy v Miru (myšlenková mapa, persony, sitemap, flow): https://miro.com/app/board/uXjVIpEXRLo=/

* **Nový web online:** https://4613nikola-oss.github.io/nikys-kitchen-web/ · kód: https://github.com/4613nikola-oss/nikys-kitchen-web
* Appka online: https://4613nikola-oss.github.io/jidlo-od-a-z/
* Kód appky: https://github.com/4613nikola-oss/jidlo-od-a-z
* Kód starého webu: https://github.com/4613nikola-oss/nikys-kitchen
* Podklady na GitHubu: https://github.com/4613nikola-oss/nikys-kitchen-projekt
* Shopify ukázkový obchod: https://admin.shopify.com/store/nikys-krabicky
* E-commerce akademie (modul 16 Shopify): https://claude.ai/artifact/LMsffmgAa9jSQo5jL4Ugpm
* Zápisek „Databáze pro Niky's Kitchen“ v Notionu: https://app.notion.com/p/4118e89419e08160afb9e772c22b1c57
* Kurz „Jak vznikly účty, Hrnec, CRM a nový vzhled“ v Notionu (postup krok za krokem, úkol se Supabase, slovníček): https://app.notion.com/p/42a8e89419e0817390b6daacd228cb85
* Docker obraz: https://hub.docker.com/r/nikolapaluskova/jidlo-od-a-z
