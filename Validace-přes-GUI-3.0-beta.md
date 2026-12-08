> **Verze 3.0-beta.** Tato stránka popisuje předběžné vydání 3.0-beta a může se ještě měnit. Pro aktuální verzi 2.9 platí [původní stránka](https://github.com/NLCR/komplexni-validator/wiki/Validace-p%C5%99es-GUI).

> **Co se změnilo proti 3.0-beta.** Menu mají nové názvy a členění (**Validace**, **Výsledky**, **Nastavení**, **Nápověda**), přibyla položka **Validace → Zavřít validaci** a aplikace má nový vzhled: modrý pruh s nabídkou, modré hlavičky dialogů a nová ikona. Klávesa Esc zavře také okno O aplikaci a v okně Externí nástroje funguje jako Pokračovat. Dialogy se otevírají nad oknem, ze kterého se otevírají. **Snímky obrazovky zatím ukazují vzhled 3.0-beta (bílé hlavičky, staré názvy nabídek) a budou nahrazeny.** Přehled všech změn je na stránce [Přehled změn](https://github.com/NLCR/komplexni-validator/wiki/Přehled-změn-3.0-beta).

Tato stránka popisuje validaci v grafické aplikaci Komplexní validátor 3.0. Instalaci aplikace a externích nástrojů popisuje stránka [Instalace](https://github.com/NLCR/komplexni-validator/wiki/Instalace-3.0-beta), validaci z příkazového řádku stránka [Validace](https://github.com/NLCR/komplexni-validator/wiki/Validace-3.0-beta). Snímky obrazovky jsou z macOS. Na Windows a Linuxu vypadají okna stejně, liší se jen vzhledem systému (rámeček okna, písmo) a klávesovými zkratkami (viz poslední oddíl).

# Spuštění aplikace #
Aplikaci spusťte podle návodu na stránce [Instalace](https://github.com/NLCR/komplexni-validator/wiki/Instalace-3.0-beta). Při startu se nejdřív načte konfigurace validátoru (pravidla pro jednotlivé verze DMF, slovníky) a pak aplikace zkontroluje, které externí nástroje najde. Zobrazí se okno **Externí nástroje**:

![Okno Externí nástroje při startu aplikace](images/gui-01-nastroje-pri-startu.png)

Tabulka ukazuje u každého nástroje, k čemu slouží a v jakém je stavu:
 * **nalezen** s číslem verze (zelená tečka),
 * **nenalezen** (šedá tečka),
 * **chyba při spuštění** (červená tečka); u nedostupného nástroje je odkaz **Podrobnosti…** s výstupem kontroly a návodem k instalaci,
 * u nalezeného nástroje s verzí, kterou validátor neověřil, se zobrazí „neověřená verze“ a žlutá tečka.

Nástroje jsou **volitelné**. Bez nástroje se kontroly souborů, které ho potřebují, přeskočí a protokol to uvede. Pokud nástroj leží v adresáři, který aplikace nezná, zadejte ho tlačítkem **Nastavit cestu…** (zadává se adresář, ve kterém je spustitelný soubor nástroje). Cesta se hned zkontroluje. Tlačítko **Zrušit cestu** (jen u nástroje s nastavenou cestou) nastavení odstraní. Instalace nástrojů a odkaz na podporované verze jsou na stránce [Instalace](https://github.com/NLCR/komplexni-validator/wiki/Instalace-3.0-beta) (odkazy „Návod k instalaci nástrojů“ a „Podporované verze nástrojů“ v dolní části okna).

Okno zavřete tlačítkem **Pokračovat** (nebo klávesou Esc či křížkem, aplikace tím neskončí; Esc nefunguje, dokud kontrola běží). Když jsou všechny nástroje nalezeny a okno se už dříve zobrazilo, zavře se samo. Kontrolu nástrojů zopakujete tlačítkem **Zkontrolovat znovu**. Odkaz **Zkontrolovat nástroje** v hlavním okně otevře Nastavení na záložce Externí nástroje.

Po zavření se zobrazí hlavní okno:

![Hlavní okno aplikace před první validací](images/gui-02-hlavni-okno.png)

Je v něm jediné tlačítko **Nová validace…** a pod ním přehled: kolik verzí fDMF je načteno a kolik externích nástrojů je dostupných. Nahoře je menu **Validace**, **Výsledky**, **Nastavení** a **Nápověda** (Nápověda na webu a O aplikaci).

# Nová validace #
Dialog otevřete tlačítkem **Nová validace…** nebo v menu **Validace → Nová validace…**.

![Dialog Nová validace](images/gui-03-nova-validace.png)

1. U položky **Zdroj** zvolte, co chcete validovat:
   * **Adresář** – jeden balíček rozbalený v adresáři,
   * **Soubor ZIP** – jeden balíček zabalený v archivu ZIP,
   * **Skupina balíčků** – adresář (nebo soubor ZIP), jehož podadresáře a soubory ZIP jsou samostatné balíčky; validují se postupně jeden po druhém.
2. Tlačítkem **Vybrat…** zvolte balíček, nebo cestu zapište do pole. U skupiny nabídne tlačítko **Vybrat…** adresář s balíčky nebo soubor ZIP se skupinou.
3. Aplikace balíček **rozpozná**: typ dokumentu podle METS a verzi DMF podle `info.xml` (u souboru ZIP bez rozbalení). V rámečku „Rozpoznáno v balíku“ vidíte, proti které verzi se bude validovat. U skupiny se rozpozná každý balíček zvlášť a rámeček ukáže jejich počet podle typů (například „4× Jednotky fondu 0.2“).
4. Podle potřeby rozbalte některou ze sbalených sekcí (viz níže).
5. U položky **Výstupy** případně zaškrtněte **Protokol v XML** a **Textový log**. U textového logu lze zvolit podrobnost (úplně vše; jen sekce a pravidla obsahující chyby; jen sekce obsahující chyby; jen validní/nevalidní). Obě volby jsou ve výchozím stavu vypnuté. Soubory se ukládají do adresáře protokolů (viz Nastavení, záložka Adresáře a protokoly).
6. Tlačítkem **Validovat** validaci spusťte.

Skupina balíčků a soubor ZIP vypadají v dialogu stejně, mění se jen popisky:

![Dialog Nová validace se zdrojem Skupina balíků](images/gui-06-nova-validace-skupina.png)

Soubor ZIP se při validaci rozbalí do dočasného adresáře, který se po validaci smaže. U jednoho balíčku ukazuje průběh rozbalování samostatné okno, u skupiny hlavní okno; rozbalování lze zrušit.

## Sbalené sekce dialogu ##
Každá ze tří sekcí ukazuje v záhlaví aktuální stav a rozbalí se odkazem na pravé straně (**Změnit**, **Zobrazit**).

**Verze DMF.** Ve výchozím stavu se balíček validuje podle verze, kterou uvádí. Pokud balíček verzi neuvádí, použije se výchozí verze z Nastavení. Tady můžete verzi pro tuto validaci **vynutit**:

![Rozbalená sekce Verze DMF](images/gui-04-nova-validace-verze.png)

Zobrazuje se jen typ rozpoznaný v balíčku. Odkaz **Nastavit verze pro všechny typy dokumentů…** zobrazí všechny typy, odkaz **Změnit výchozí verze…** otevře Nastavení. U skupiny vynucená verze platí pro všechny balíčky daného typu.

**Externí nástroje.** Zobrazí, které nástroje se pro rozpoznaný typ balíčku použijí a v jakém jsou stavu. Zrušením zaškrtnutí se nástroj **vypne jen pro tuto validaci** (u skupiny pro celou skupinu) a protokol to uvede:

![Rozbalená sekce Externí nástroje](images/gui-05-nova-validace-nastroje.png)

Nástroje, které se pro daný typ nepoužívají, jsou zašedlé. Odkaz **Nastavit cesty k nástrojům…** otevře Nastavení, odkaz **Zkontrolovat znovu** zopakuje kontrolu.

**Přeskočená pravidla.** Ukazuje, které sekce pravidel jsou pro daný typ a verzi DMF přeskočené (podle Nastavení). Přeskočené sekce se nevalidují. Odkaz **Vybrat sekce k přeskočení…** otevře příslušnou záložku Nastavení; přeskakovat lze jen celé sekce.

# Průběh validace #
Po stisku **Validovat** se dialog zavře a v hlavním okně se zobrazí průběh:

![Průběh validace](images/gui-07-prubeh.png)

Horní lišta ukazuje název balíčku, typ a verzi DMF, dobu běhu a průběžné počty chyb, varování a informací. Pod ní je ukazatel s aktuální sekcí, pravidlem a počtem hotových pravidel. Seznam sekcí ukazuje stav každé sekce (čeká, probíhá, hotová). Hotové sekce a jejich pravidla můžete procházet už během validace. Během běhu jsou menu **Nastavení** a **Výsledky** nedostupná.

**Zrušení validace:** tlačítkem **Zrušit validaci** v horní liště, nebo v menu **Validace → Zrušit validaci**. Výsledky pravidel, která už doběhla, zůstanou; sekce a pravidla, která nedoběhla, jsou označená „zrušeno“ a verdikt je „Zrušeno“.

![Zrušená validace](images/gui-08-zruseno.png)

# Výsledky validace #
Po skončení validace se v horní liště zobrazí **verdikt** (Validní, Nevalidní) a počty chyb, varování a informací. Výsledky jsou ve třech panelech zleva doprava:

![Výsledky validace](images/gui-09-vysledky.png)

1. **Sekce** – skupiny pravidel validace. Barva tečky ukazuje nejzávažnější nález v sekci, číslo vpravo počet nálezů podle závažnosti.
2. **Pravidla** vybrané sekce, nad nimi popis sekce.
3. **Problémy** vybraného pravidla, nad nimi popis pravidla. Každý problém má úroveň ERROR, WARNING nebo INFO.

Nad panely jsou **filtry**: zaškrtávátka chyby, varování a informace určují, jaké problémy se zobrazí, a **jen sekce a pravidla s problémy** skryje sekce a pravidla bez nálezů:

![Výsledky s filtrem chyb a varování](images/gui-10-vysledky-filtr.png)

**Kopírování:** problém zkopírujete do schránky kontextovou nabídkou (**Kopírovat problém**, **Kopírovat všechny zobrazené problémy**) nebo zkratkou Cmd+C (Ctrl+C) po výběru problému. Kontextová nabídka sekce a pravidla kopíruje jejich název a popis.

**Protokol a log:** pokud jste při validaci zapnuli protokol XML nebo textový log, jsou v horní liště odkazy **Protokol XML** a **Textový log**; otevřou soubor ve výchozí aplikaci systému. Ikona složky vedle odkazu (**Zobrazit ve složce**) ukáže soubor ve správci souborů. Totéž nabízí menu **Výsledky** (**Otevřít protokol XML**, **Zobrazit protokol XML ve složce**, **Otevřít textový log**, **Zobrazit textový log ve složce**).

**Validovat znovu:** tlačítko v horní liště (nebo menu **Validace → Validovat znovu**) spustí validaci téhož balíčku nebo skupiny bez otevření dialogu. Zůstanou volby z dialogu Nová validace (vynucené verze DMF, vypnuté nástroje, výstupy a podrobnost logu); výchozí verze DMF, přeskakovaná pravidla a adresář protokolů se vezmou z aktuálního Nastavení. Změníte-li tedy něco v Nastavení, můžete rovnou ověřit, jak se výsledek změní.

**Zavření validace:** menu **Validace → Zavřít validaci** zavře zobrazený výsledek (dokončené, zrušené i neúspěšné validace) a vrátí hlavní okno na úvodní obrazovku. Protokol a log na disku zůstávají. Během validace položka dostupná není, validaci je nejdřív potřeba zrušit.

# Skupina balíčků #
Při validaci skupiny se v hlavním okně nahoře zobrazí **tabulka balíčků** (balíček, typ a verze, výsledek, počty chyb, varování a informací, doba) a pod ní výsledky balíčku vybraného v tabulce, ve třech panelech jako u jednoho balíčku. Horní lišta ukazuje počty validních a nevalidních balíčků.

![Výsledky validace skupiny balíčků](images/gui-11-skupina.png)

 * Výsledky balíčku si můžete prohlížet už během validace, jakmile je hotový.
 * Zaškrtávátko **jen nevalidní** nad tabulkou zobrazí jen nevalidní balíčky.
 * Kontextová nabídka řádku tabulky nabízí **Validovat znovu jen tento balík** (po skončení validace skupiny), otevření a zobrazení protokolu XML a textového logu ve složce a zkopírování cesty k balíčku.
 * Protokol a log vznikají pro každý balíček zvlášť.
 * Tlačítko **Exportovat souhrn do CSV…** (nebo menu **Výsledky → Exportovat souhrn do CSV…**) uloží tabulku do souboru CSV. Soubor obsahuje pro každý balíček cestu, typ, verzi DMF, verdikt, počty chyb, varování a informací, dobu, cesty k protokolu a logu a případnou chybovou hlášku.
 * Zrušení a „Validovat znovu“ fungují jako u jednoho balíčku, zrušení se týká celé skupiny.

# Nastavení #
Okno otevřete v menu **Nastavení → Nastavení…**. Je rozdělené do záložek. Změny se ukládají tlačítkem **Uložit**.

## Výchozí verze DMF ##
Verze, proti které se balíček validuje, když ji sám neuvádí. Balíček s uvedenou verzí se validuje podle ní (pokud ji v dialogu Nová validace nevynutíte). Pro každý typ dokumentu je v nabídce „výchozí validátoru“ nebo konkrétní verze; sloupec „Použije se“ ukazuje výslednou verzi.

![Nastavení, záložka Výchozí verze DMF](images/gui-12-nastaveni-verze.png)

## Externí nástroje ##
Stejná tabulka jako při startu. Tlačítkem **Nastavit cestu…** zadáte adresář nástroje, **Zrušit cestu** nastavení odstraní (nástroj se pak hledá v systémové proměnné PATH). Nová cesta se hned zkontroluje, uloží se tlačítkem **Uložit**.

![Nastavení, záložka Externí nástroje](images/gui-13-nastaveni-nastroje.png)

## Přeskakovaná pravidla ##
Pro vybraný typ dokumentu a verzi DMF zaškrtněte sekce, které se při validaci mají přeskočit. V seznamu sekcí výsledku a v textovém logu jsou označené jako přeskočené. Každá verze DMF má vlastní seznam sekcí a nastavení zůstane uložené i po restartu aplikace.

## Slovníky ##
Seznam slovníků, podle kterých validace kontroluje kódy v metadatech (kódy zemí, jazyků, rolí MARC a kódy institucí Sigla). **Zobrazit hodnoty…** ukáže obsah slovníku. Slovník kódů institucí lze tlačítkem **Aktualizovat…** stáhnout znovu z adresy v konfiguraci; aktualizace proběhne ve vlastním okně a tlačítko Uložit se jí netýká.

## Adresáře a protokoly ##
Zobrazí adresář, do kterého se ukládají protokoly a logy, adresář konfigurace validátoru a volby výstupů (stejné jako v dialogu Nová validace; změna na jednom místě platí i na druhém). Tlačítko **Otevřít** ukáže adresář ve správci souborů, **Změnit…** umožní zvolit jiný.

![Nastavení, záložka Adresáře a protokoly](images/gui-14-nastaveni-adresare.png)

**Změna adresáře konfigurace:** vybraný adresář se hned zkontroluje (struktura a zkušební načtení); nepoužitelný adresář aplikace odmítne a ukáže důvod. Po uložení použije aplikace nový adresář až po restartu a nabídne **Restartovat teď** nebo **Později**:

![Dotaz na restart po změně adresáře konfigurace](images/gui-16-restart.png)

Pokud při startu uložený adresář konfigurace neexistuje, aplikace to oznámí a použije výchozí.

## Ukládání změn ##
Změny se uloží až tlačítkem **Uložit**. Když okno zavřete (tlačítkem Zrušit, které bez změn nese název Zavřít, klávesou Esc nebo křížkem) s neuloženými změnami, aplikace se zeptá:

![Dotaz Uložit změny?](images/gui-15-ulozit-zmeny.png)

**Uložit** změny uloží, **Neukládat** je zahodí a okno zavře, **Zpět** nechá Nastavení otevřené.

# Klávesové zkratky #
Zkratky jsou uvedené v menu u příslušných položek. Na macOS se používá klávesa Cmd, na Windows a Linuxu Ctrl.

| Zkratka | Akce |
|---|---|
| Cmd/Ctrl+N | Nová validace… |
| Cmd/Ctrl+R | Validovat znovu |
| Cmd+. (macOS), Esc (Windows, Linux) | Zrušit validaci |
| Cmd/Ctrl+, | Nastavení… |
| Cmd/Ctrl+C | v seznamu problémů zkopíruje vybraný problém |

V dialozích klávesa Esc zavře okno; v Nastavení se při neuložených změnách zeptá, v okně Externí nástroje funguje jako Pokračovat.
