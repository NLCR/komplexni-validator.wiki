> **Verze 3.0-beta.** Tato stránka popisuje předběžné vydání 3.0-beta a může se ještě měnit. Pro aktuální verzi 2.9 platí [původní stránka](https://github.com/NLCR/komplexni-validator/wiki/Validace).

> **Co se změnilo proti 3.0-beta.** CLI vytvoří protokol i tehdy, když z adresáře nejde určit typ a verzi DMF (`fdmf` s typem „Neurčeno“, jedna chyba s důvodem, návratový kód zůstává 1) a validace skupiny pak pokračuje dalším balíčkem. Hlášky o nezvalidovaném balíčku mají za „Chyba:“ mezeru. Nástroj, který soubor nezkontroloval, se hlásí jednou chybou a cesta k balíku smí na Windows obsahovat znaky mimo znakovou sadu systému. U e-publikací se mění výsledek validace (název balíčku, duplicitní identifikátory, UUID, identifikátory z INFO), v profilech MIX archivní kopie se jinak kontroluje element `TargetData`. Podrobnosti jsou na stránce [Přehled změn](https://github.com/NLCR/komplexni-validator/wiki/Přehled-změn-3.0-beta).

Tato stránka popisuje validaci z příkazového řádku (CLI) ve verzi 3.0. Validaci v grafické aplikaci popisuje stránka [Validace přes GUI](https://github.com/NLCR/komplexni-validator/wiki/Validace-přes-GUI-3.0-beta), instalace aplikací a externích nástrojů stránka [Instalace](https://github.com/NLCR/komplexni-validator/wiki/Instalace-3.0-beta).

# Co stáhnout a jak spustit #
Ze stránky [vydání](https://github.com/NLCR/komplexni-validator/releases) stáhněte `KomplexniValidatorCLI-<verze>.zip` a rozbalte ho. Archiv obsahuje soubor `KomplexniValidatorCLI.jar` a adresář `validatorConfig` s pravidly pro jednotlivé verze DMF. CLI potřebuje **Javu 17 nebo novější** (ověříte příkazem `java -version`); JavaFX není potřeba.

Základní podoba příkazu, spuštěného v rozbaleném adresáři (Linux, macOS):
```
java -jar KomplexniValidatorCLI.jar \
    --action VALIDATE_PSP \
    --psp /cesta/k/baliku \
    --config-dir validatorConfig
```
Totéž ve Windows (příkazový řádek `cmd`, znak `^` na konci řádku pokračuje příkaz na dalším řádku):
```
java -jar KomplexniValidatorCLI.jar ^
    --action VALIDATE_PSP ^
    --psp D:\Data\baliky\nk-00027x ^
    --config-dir validatorConfig
```
Parametr `--config-dir` je u validace povinný, žádná výchozí hodnota neexistuje. Nápovědu s přehledem všech parametrů vypíše `java -jar KomplexniValidatorCLI.jar --help`, verzi a datum sestavení `--version`.

Na Linuxu spouštějte validátor s UTF-8 locale (například `LANG=C.UTF-8 java -jar …`), jinak se ve výpisu místo diakritiky zobrazí otazníky a Java nenajde balíček, jehož cesta diakritiku obsahuje. Podrobnosti jsou na stránce [Instalace](https://github.com/NLCR/komplexni-validator/wiki/Instalace-3.0-beta).

Akce se zadává parametrem `--action` (zkráceně `-a`). Pro validaci slouží `VALIDATE_PSP` (jeden balíček) a `VALIDATE_PSP_GROUP` (skupina balíčků). Další akce jsou popsané na konci stránky.

# Typy dokumentů #
Balíček se validuje podle standardu DMF (Definice metadatových formátů) pro jeho typ dokumentu, v konkrétní verzi; pravidla pro jednu verzi DMF se nazývají fDMF (viz [Home](https://github.com/NLCR/komplexni-validator/wiki)). Typ dokumentu a tím i použité DMF validátor určí z atributu `TYPE` kořenového elementu hlavního souboru METS (soubor XML s `mets` v názvu v kořenovém adresáři balíčku). Typ se nezadává. Každý typ má zkratku, kterou používají volby pro vynucení a preferenci verze DMF:

| zkratka | typ dokumentu | hodnota METS `TYPE` |
|---|---|---|
| `mon` | monografie | `Monograph` |
| `per` | periodika | `Periodical` |
| `adg` | zvuk, gramodesky | `sound recording` |
| `adf` | zvuk, fonoválečky | `audio cylinder` |
| `adi` | zvuk, kompaktní disky | `audio disc` |
| `adn` | zvuk bez nosiče | `digital audio` |
| `dad` | datové disky | `data_disc` |
| `fdu` | jednotky fondu | `Clipping`, `Clipping index`, `Card index` |
| `emo` | e-monografie | `electronic_monograph` |
| `epe` | e-periodika | `electronic_periodical` |
| `sep` | skládaná e-periodika | `electronic_coll_journal` |

Podporované verze DMF pro každý typ a verze, které se použijí, když je balíček neuvádí, jsou v [README](https://github.com/NLCR/komplexni-validator/blob/master/README.md#podporovan%C3%A9-dmf), aby se seznam neudržoval na dvou místech.

# Validace jednoho balíčku #
Balíčkem může být adresář, nebo soubor ZIP.

**Adresář:**
```
java -jar KomplexniValidatorCLI.jar \
    --action VALIDATE_PSP \
    --psp /cesta/k/adresari/baliku \
    --config-dir validatorConfig
```
```
java -jar KomplexniValidatorCLI.jar ^
    --action VALIDATE_PSP ^
    --psp D:\Data\baliky\nk-00027x ^
    --config-dir validatorConfig
```

**Soubor ZIP** vyžaduje navíc adresář pro dočasné soubory (`--tmp-dir`, zkráceně `-t`). Adresář musí existovat a být zapisovatelný:
```
java -jar KomplexniValidatorCLI.jar \
    --action VALIDATE_PSP \
    --psp /cesta/k/baliku.zip \
    --tmp-dir /cesta/k/docasnemu/adresari \
    --config-dir validatorConfig
```
```
java -jar KomplexniValidatorCLI.jar ^
    --action VALIDATE_PSP ^
    --psp D:\Data\baliky\nk-00027x.zip ^
    --tmp-dir D:\Data\tmp ^
    --config-dir validatorConfig
```
Validátor archiv rozbalí do podadresáře `<název souboru ZIP>_extracted` v adresáři pro dočasné soubory (existující podadresář téhož jména nejdřív smaže) a validuje rozbalený balíček. Obsahuje-li archiv jediný adresář nejvyšší úrovně, je balíčkem on, jinak kořen archivu. Rozbalené soubory validátor po validaci nemaže. Bez `--tmp-dir` skončí validace ZIP chybou (hlášenou na chybový výstup, viz [návratové kódy](#návratové-kódy)).

# Validace skupiny balíčků #
Akce `VALIDATE_PSP_GROUP` validuje postupně všechny balíčky v adresáři nebo v souboru ZIP. Skupinu určuje parametr `--psp-group` (místo `--psp`). Balíčky ve skupině mohou být adresáře i soubory ZIP.

Skupina v adresáři:
```
java -jar KomplexniValidatorCLI.jar \
    --action VALIDATE_PSP_GROUP \
    --psp-group /cesta/k/adresari/s/baliky \
    --xml-protocol-dir /cesta/k/adresari/pro/protokoly \
    --config-dir validatorConfig
```
```
java -jar KomplexniValidatorCLI.jar ^
    --action VALIDATE_PSP_GROUP ^
    --psp-group D:\Data\baliky ^
    --xml-protocol-dir D:\Data\protokoly ^
    --config-dir validatorConfig
```
Skupina v jednom souboru ZIP (obsahuje-li archiv jediný adresář nejvyšší úrovně, jsou skupinou jeho podadresáře, jinak adresáře a soubory v kořeni archivu); `--tmp-dir` je povinný:
```
java -jar KomplexniValidatorCLI.jar \
    --action VALIDATE_PSP_GROUP \
    --psp-group /cesta/ke/skupine.zip \
    --tmp-dir /cesta/k/docasnemu/adresari \
    --xml-protocol-dir /cesta/k/adresari/pro/protokoly \
    --config-dir validatorConfig
```
```
java -jar KomplexniValidatorCLI.jar ^
    --action VALIDATE_PSP_GROUP ^
    --psp-group D:\Data\skupina.zip ^
    --tmp-dir D:\Data\tmp ^
    --xml-protocol-dir D:\Data\protokoly ^
    --config-dir validatorConfig
```
Co je dobré vědět:
 * Konfigurace, externí nástroje a jejich verze se zjišťují jen jednou pro celou skupinu. Každý balíček se pak validuje samostatně a dostane vlastní výpis i vlastní verdikt (celkový souhrn za skupinu se nevypisuje).
 * Typ a verze DMF se určují pro každý balíček zvlášť, ve skupině tedy mohou být balíčky různých typů.
 * Soubor ve skupině, který není adresář ani ZIP, validátor přeskočí s hláškou „není adresář ani soubor ZIP, ignoruji“.
 * Balíček, ze kterého nejde určit typ a verze DMF (chybí nebo je víckrát hlavní soubor METS či soubor INFO, XML soubor nejde načíst, METS uvádí neznámý typ dokumentu nebo pro typ a verzi DMF nejsou v konfiguraci pravidla), se nezvaliduje, ale dostane protokol s jedinou chybou a validace skupiny **pokračuje dalším balíčkem**. Pořadí balíčků určuje souborový systém. Výsledný návratový kód je 1, když se nezvalidoval aspoň jeden balíček; podrobnosti jsou v oddílu [Návratové kódy](#návratové-kódy).
 * Protokol XML se u skupiny ukládá jen do adresáře (`--xml-protocol-dir`); parametr `--xml-protocol-file` se u skupiny ignoruje.

# Verze DMF #
Verze DMF, podle které se balíček validuje, se určí v tomto pořadí:
 1. **vynucená verze** (`--forced-dmf-<typ>-version`): platí vždy, bez ohledu na data balíčku,
 2. verze z balíčku: element `metadataversion` v souboru INFO (`info.xml`),
 3. **preferovaná verze** (`--preferred-dmf-<typ>-version`): použije se, když balíček verzi neuvádí,
 4. výchozí verze daného typu (viz [README](https://github.com/NLCR/komplexni-validator/blob/master/README.md#podporovan%C3%A9-dmf)).

`<typ>` je zkratka z tabulky výše, volby existují pro všech jedenáct typů. Například:
```
--forced-dmf-fdu-version 0.1
--preferred-dmf-mon-version 2.2
--forced-dmf-emo-version 3.0
```
Balíček s verzí, pro kterou v `validatorConfig` nejsou pravidla, se nezvaliduje: CLI vypíše zjištěnou nebo vynucenou verzi, seznam podporovaných verzí daného typu a skončí kódem 1 (příklad: `--forced-dmf-fdu-version 9.9` vypíše „Podporované verze (Jednotky fondu): 0.1, 0.2.“). Volby se vztahují vždy jen na balíčky svého typu; vynucená verze pro `mon` nemá vliv na periodika.

Volby `--preferred-dmf-sr-version` a `--forced-dmf-sr-version`, které uváděly starší verze této stránky, validátor nezná a skončí chybou „Unrecognized option“. Zkratky `emon`, `eper` a `comper` ze starého Validátoru e-publikací viz [níže](#přechod-z-validátoru-e-publikací).

# Externí nástroje #
Pro kontrolu obrazových (JPEG 2000), zvukových (WAV, MP3) a e-publikačních (PDF, EPUB) souborů validátor používá externí nástroje. Všechny jsou volitelné. Postup instalace, podporované verze a to, jaký adresář se u kterého nástroje zadává, je na stránce [Instalace](https://github.com/NLCR/komplexni-validator/wiki/Instalace-3.0-beta) a v README: [Podporované verze nástrojů](https://github.com/NLCR/komplexni-validator/blob/master/README.md#podporovan%C3%A9-verze-n%C3%A1stroj%C5%AF).

| nástroj | zadání adresáře | vypnutí |
|---|---|---|
| ImageMagick | `--imagemagick-path` | `--disable-imagemagick` |
| JHOVE | `--jhove-path` | `--disable-jhove` |
| Jpylyzer | `--jpylyzer-path` | `--disable-jpylyzer` |
| Kakadu | `--kakadu-path` | `--disable-kakadu` |
| MP3val | `--mp3val-path` | `--disable-mp3val` |
| shntool | `--shntool-path` | `--disable-shntool` |
| Checkmate | `--checkmate-path` | `--disable-checkmate` |
| veraPDF | `--verapdf-path` | `--disable-verapdf` |
| EPUBCheck | `--epubcheck-path` | `--disable-epubcheck` |

Zadává se **adresář**, ve kterém je spustitelný soubor nástroje, ne samotný soubor. Bez zadané cesty se nástroj hledá v proměnné PATH; výjimkou je EPUBCheck, u něhož se bez cesty hledá `epubcheck.jar` v pracovním adresáři. Je-li zadána cesta i vypnutí téhož nástroje, vypnutí má přednost.

Příklad s nástroji zadanými cestou:
```
java -jar KomplexniValidatorCLI.jar \
    --action VALIDATE_PSP --psp /cesta/k/baliku --config-dir validatorConfig \
    --jhove-path /opt/jhove-1.34.0 --jpylyzer-path /usr/bin \
    --verapdf-path /opt/verapdf --epubcheck-path /opt/epubcheck-5.4.0
```
```
java -jar KomplexniValidatorCLI.jar ^
    --action VALIDATE_PSP --psp D:\Data\baliky\nk-00027x --config-dir validatorConfig ^
    --jhove-path "C:\Program Files\jhove" --kakadu-path "C:\Tools\Kakadu"
```
Příklad bez jakýchkoli nástrojů (kontroly souborů, které nástroj potřebují, se přeskočí):
```
java -jar KomplexniValidatorCLI.jar \
    --action VALIDATE_PSP --psp /cesta/k/baliku --config-dir validatorConfig \
    --disable-imagemagick --disable-jhove --disable-jpylyzer --disable-kakadu \
    --disable-mp3val --disable-shntool --disable-checkmate --disable-verapdf --disable-epubcheck
```

## Co validátor s nástroji dělá ##
Na začátku výpisu validátor u každého nástroje uvede, jestli ho našel a v jaké verzi, například:
```
Kontroluji dostupnost nástroje MP3val: nalezen, verze: MP3val 0.1.8
Kontroluji dostupnost nástroje JHOVE: nenalezen (Cannot run program "jhove": error=2, No such file or directory)
Vypnuto použití nástroje Kakadu.
```
 * **Nástroj není dostupný** (nenalezen, nepodařilo se zjistit jeho verzi): pro validaci se vypne. Pravidla, která ho používají, ohlásí jednu informaci (INFO) „nástroj … není dostupný“ a soubory se jím nekontrolují. Validace tím neselže a verdikt se nemění.
 * **Neověřená verze**: nástroj má verzi, která není v seznamu ověřených řad (`verifiedVersions` v [externalUtils.xml](https://github.com/NLCR/komplexni-validator/blob/master/modules/sharedModule/src/main/resources/nkp/pspValidator/shared/validatorConfig/externalUtils.xml)). Pod řádkem s verzí je v CLI poznámka „neověřená verze, ověřené řady: …“, protokol má u každého pravidla, které nástroj používá, jednu informaci (INFO) „nástroj … je ve verzi …, která nebyla s validátorem ověřena“. Validace běží dál a výsledky ani verdikt se nemění.
 * **Nástroj selže při kontrole konkrétního souboru** (spadne, nespustí se, skončí neobvyklým návratovým kódem nebo v jeho výstupu chybí údaj, že soubor zpracoval, například když soubor nenajde nebo nepřečte): u souboru se ohlásí jedna chyba (ERROR) „nástroj … soubor nezkontroloval“ s kódem a začátkem výstupu nástroje. U ImageMagicku a Kakadu se chybějící údaj hlásí jen tehdy, když profil u souboru sám žádný problém nenašel; vadný soubor tyto nástroje ohlásí vlastní chybou.

# Resolver URN:NBN #
Kontrola registrace identifikátorů URN:NBN se ptá Resolveru (CZIDLO) na síti. Výchozí je produkční instalace https://resolver.nkp.cz. Parametrem `--urnnbn-resolver-url` ji lze přepnout na jinou, například testovací:
```
--urnnbn-resolver-url https://resolver-test.nkp.cz
```
Adresa musí začínat `https://`. Adresu `http://` (lokální testovací instalace bez TLS) validátor přijme jen s přepínačem `--urnnbn-resolver-allow-http`; bez něj skončí chybou „Resolver URN:NBN na http:// … je povolený jen pro testovací instalace“ a validace se nespustí. Přesměrování z `http` na `https` validátor neprovádí, je potřeba zadat cílovou adresu.

Bez připojení k síti ohlásí kontrola u každého identifikátoru URN:NBN chybu „chyba připojení“. Chcete-li validovat offline, lze kontrolu přeskočit systémovou vlastností Javy (zadává se před `-jar`); pravidlo pak ohlásí jedinou informaci „kontrola registrace URN:NBN v Resolveru přeskočena“:
```
java -Dkv.skipUrnNbnResolver=true -jar KomplexniValidatorCLI.jar …
```

# Výstup #
CLI vypisuje průběh validace na standardní výstup: platformu, adresář konfigurace, výsledek zjišťování nástrojů, zpracovávaný balíček a použitou verzi DMF a nakonec problémy podle zvolené podrobnosti a souhrn, například:
```
Bude použita verze standardu Jednotky fondu 0.1
Validátor inicializován, spouštím validace

Celkem: 136 problémů (135x INFO, 1x WARNING), balík je: validní
Validováno Komplexním Validátorem ve verzi 3.0-beta, build z 26. 11. 2026
```
Problémy mají úroveň INFO, WARNING nebo ERROR. Balík je **nevalidní**, má-li aspoň jednu chybu úrovně ERROR; informace a varování verdikt nemění.

## Podrobnost výpisu ##
Parametr `-v` (`--verbosity`) nabývá hodnot 0 až 3, výchozí je 2. Hodnota mimo rozsah (nebo nečíselná) skončí chybou.

| `-v` | co se vypíše |
|---|---|
| 0 | jen celkový počet problémů a verdikt validní/nevalidní |
| 1 | navíc počty problémů v jednotlivých sekcích |
| 2 | navíc pravidla s problémy a popis každého problému (výchozí) |
| 3 | vše, včetně sekcí a pravidel bez problémů |

Pro dávkové zpracování bývá vhodnější nižší podrobnost a XML protokol, který obsahuje všechny problémy bez ohledu na `-v`.

## Protokol XML ##
Úplný výsledek validace (všechny problémy, bez ohledu na `-v`) se ukládá do protokolu XML v UTF-8, který čte například webový validátor. Uložení se zapíná parametry:
```
--xml-protocol-file SOUBOR
--xml-protocol-dir ADRESAR
```
 * `--xml-protocol-file` ukládá protokol jednoho balíčku (akce `VALIDATE_PSP`) do zadaného souboru; existující soubor se nejdřív smaže.
 * `--xml-protocol-dir` ukládá protokol každého balíčku do zadaného adresáře, který musí existovat. Soubor se jmenuje `<rok_měsíc_den_hodina_minuta_sekunda>_<název adresáře balíčku>.xml`, například `2026_11_26_23_20_25_nk-00027x.xml`. U skupiny balíčků je to jediná možnost.
 * Jsou-li zadané oba, použije se `--xml-protocol-file`.
 * Bez nich se protokol neukládá.
 * Nepodaří-li se protokol zapsat (například adresář neexistuje), CLI vypíše „Xml export se nepodařilo vytvořit“ s důvodem; validace se dokončí a výsledek je ve výpisu.

# Návratové kódy #
Zda je balíček validní, poznáte z výpisu a z protokolu XML, ne z návratového kódu:
 * U každého zvalidovaného balíčku výpis obsahuje řádek „Celkem: … balík je: validní“ (nebo „nevalidní“). Nevalidní balík návratový kód nemění.
 * Protokol XML (je-li zadán `--xml-protocol-file` nebo `--xml-protocol-dir`) vznikne pro balíček, který se zvalidoval, i pro balíček, ze kterého nejde určit typ a verze DMF (viz níže). Nevznikne u balíčku, který nejde přečíst nebo rozbalit.

Návratové kódy CLI:

| kód | význam |
|-----|--------|
| `0` | validace proběhla a protokol vznikl (balíček může být validní i nevalidní), nebo byla vyžádána nápověda či verze |
| `1` | balíček (u skupiny aspoň jeden) se nezvalidoval: nejde určit jeho typ a verzi DMF nebo pro ně není fDMF (protokol přesto vznikne, viz níže), nejde přečíst nebo rozbalit, nebo jeho data nejdou zpracovat; neexistuje; stejný kód dává i neodchycená chyba |
| `2` | chyba použití: chybějící nebo neznámý parametr či akce, chybná hodnota parametru |
| `3` | chyba konfigurace validátoru: adresář `--config-dir` neexistuje, chybí v něm `manifest.properties`, má jinou hlavní verzi nebo je vadný |

Když CLI nedokáže určit typ dokumentu a verzi DMF (v adresáři chybí nebo je víckrát soubor METS či INFO, některý z nich není well-formed, METS má neznámý typ, pro zjištěnou verzi není fDMF, nebo adresář balíček vůbec neobsahuje), balíček se nezvaliduje, ale textový výpis i protokol XML (pokud je vyžádán) přesto vzniknou. Protokol je platný podle stejného schématu jako ostatní: element `fdmf` má `type="Neurčeno"` a prázdnou `version`, verdikt je nevalidní a jediná sekce „Rozpoznání balíku“ má jedno pravidlo `PACKAGE_RECOGNIZED` s jednou chybou (ERROR), která uvádí důvod. Stejná hláška jde i na chybový výstup a návratový kód zůstává 1. Ve skupině balíčků takový balíček dostane protokol a validace pokračuje dalším balíčkem. GUI se v těchto případech chová jako dřív: problém ohlásí a protokol nevytvoří.

Do verze 2.9 končily chyby použití a chyby konfigurace kódem 0. Kdo návratový kód vyhodnocuje ve skriptech, ať si to zkontroluje.

# Cesty s mezerami a diakritikou #
Cesty k balíčkům, ke konfiguraci i k nástrojům smějí obsahovat mezery a českou diakritiku. Cesty s mezerami uvádějte v uvozovkách:
```
java -jar KomplexniValidatorCLI.jar ^
    --action VALIDATE_PSP ^
    --psp "D:\Moje data\Balíčky\nk-00027x" ^
    --config-dir "C:\Program Files\Komplexní validátor\validatorConfig"
```
Ve Windows nekončete cestu v uvozovkách zpětným lomítkem (`"D:\Data\"`), příkazový řádek by uvozovku vzal jako součást hodnoty. Cesta k balíku smí na Windows obsahovat i znaky mimo znakovou sadu systému (například řecká nebo ruská písmena), výjimky jsou na stránce [Instalace](https://github.com/NLCR/komplexni-validator/wiki/Instalace-3.0-beta).

# Přechod z Validátoru e-publikací #
Funkce Validátoru e-publikací jsou ve verzi 3.0 součástí Komplexního validátoru, e-publikace se validují stejnou akcí `VALIDATE_PSP` jako ostatní balíčky. Typ se pozná z METS `TYPE` (`electronic_monograph`, `electronic_periodical`, `electronic_coll_journal`).

Zkratky typů v názvech voleb se změnily. Staré volby validátor přijímá dál jako zastaralé aliasy, aby fungovaly stávající skripty:

| starý tvar | nový tvar |
|---|---|
| `--preferred-dmf-emon-version`, `--forced-dmf-emon-version` | `--preferred-dmf-emo-version`, `--forced-dmf-emo-version` |
| `--preferred-dmf-eper-version`, `--forced-dmf-eper-version` | `--preferred-dmf-epe-version`, `--forced-dmf-epe-version` |
| `--preferred-dmf-comper-version`, `--forced-dmf-comper-version` | `--preferred-dmf-sep-version`, `--forced-dmf-sep-version` |

Zadá-li se nový i starý tvar, má přednost nový. V nových skriptech používejte jen nový tvar. Soubory PDF a EPUB kontrolují nástroje veraPDF (`--verapdf-path`) a EPUBCheck (`--epubcheck-path`), viz [Externí nástroje](#externí-nástroje).

Rozdíly ve výsledcích proti Validátoru e-publikací 2.4, které se týkají identifikátorů:
 * Název balíčku, který není odvozen od UUID nebo URN:NBN intelektuální entity balíčku (u e-periodik číslo nebo příloha, u e-monografií svazek), je chyba; Validátor e-publikací hlásil varování. Pravidlo se jmenuje `PSP_ID_DERIVED_FROM_IE_ID` (dříve `PSP_ID_DERIVED_FROM_TITLE_ID`).
 * Stejný identifikátor u více záznamů (pravidla `MODS_IDENTIFIERS_NO_DUPLICATES_ACROSS_DMDSECS` a `DC_IDENTIFIERS_NO_DUPLICATES_ACROSS_DMDSECS`) je chyba; Validátor e-publikací hlásil varování.
 * Tvar UUID v záznamech MODS se kontroluje ve všech verzích e-publikací, neplatné UUID je chyba; Validátor e-publikací ho kontroloval jen u e-monografií 2.3, 2.4 a 3.0.

Úplný seznam rozdílů je v poznámkách k vydání.

# Další akce #
**Metadatový profil** (`VALIDATE_METADATA_BY_PROFILE`): validuje jeden soubor s metadaty proti profilu z konfigurace validátoru, bez celého balíčku. Parametry `--config-dir`, `--metadata-profile-id` a `--metadata-file` jsou povinné, protokol XML lze uložit parametry `--xml-protocol-file` nebo `--xml-protocol-dir`. Identifikátor profilu má tvar `<fDMF>:<typ profilu>:<formát>:<název profilu>`, například:
```
java -jar KomplexniValidatorCLI.jar \
    --action VALIDATE_METADATA_BY_PROFILE \
    --config-dir validatorConfig \
    --metadata-profile-id monograph_1.4:biblio:mods:page_rda \
    --metadata-file /cesta/k/mods_page_rda.xml
```

**Minifikovaný balíček** (`BUILD_MINIFIED_PACKAGE`): vyrobí zmenšenou kopii balíčku, ve které jsou soubory JPEG 2000 (`.jp2`), zvukové soubory (`.wav`, `.mp3`), soubory OCR TXT a ALTO nahrazené prázdnými soubory stejného jména. Hodí se k nahrání na webovou validaci. Parametr `--psp` (adresář nebo ZIP) a `--minified-psp-dir` (existující adresář pro výsledek) jsou povinné, `--tmp-dir` ani `--config-dir` potřeba nejsou. Kopie vznikne v podadresáři `<název adresáře balíčku>_minified`, u souboru ZIP `<název souboru ZIP>_extracted_minified`:
```
java -jar KomplexniValidatorCLI.jar \
    --action BUILD_MINIFIED_PACKAGE \
    --psp /cesta/k/baliku \
    --minified-psp-dir /cesta/k/vysledku
```

# Přehled parametrů #

| parametr | význam |
|---|---|
| `-a`, `--action` | akce: `VALIDATE_PSP`, `VALIDATE_PSP_GROUP`, `VALIDATE_METADATA_BY_PROFILE`, `BUILD_MINIFIED_PACKAGE` |
| `--config-dir` | adresář `validatorConfig`, povinný pro validaci balíčku, skupiny i metadatového profilu |
| `--psp` | balíček (adresář nebo ZIP) |
| `--psp-group` | skupina balíčků (adresář nebo ZIP) |
| `-t`, `--tmp-dir` | existující adresář pro rozbalení souborů ZIP |
| `--xml-protocol-file`, `--xml-protocol-dir` | uložení protokolu XML |
| `-v`, `--verbosity` | podrobnost výpisu 0 až 3, výchozí 2 |
| `--forced-dmf-<typ>-version` | vynucená verze DMF, `<typ>` je `mon`, `per`, `adg`, `adf`, `adi`, `adn`, `dad`, `fdu`, `emo`, `epe`, `sep` |
| `--preferred-dmf-<typ>-version` | preferovaná verze DMF, stejné typy |
| `--<nástroj>-path`, `--disable-<nástroj>` | zadání adresáře a vypnutí externího nástroje (`imagemagick`, `jhove`, `jpylyzer`, `kakadu`, `mp3val`, `shntool`, `checkmate`, `verapdf`, `epubcheck`) |
| `--urnnbn-resolver-url`, `--urnnbn-resolver-allow-http` | jiná instalace Resolveru URN:NBN |
| `--metadata-profile-id`, `--metadata-file` | profil a soubor pro akci `VALIDATE_METADATA_BY_PROFILE` |
| `--minified-psp-dir` | cíl pro akci `BUILD_MINIFIED_PACKAGE` |
| `--help`, `--version` | nápověda, verze |

Aktuální nápovědu vždy vypíše `java -jar KomplexniValidatorCLI.jar --help`. Podrobnosti k CLI jsou i v [README](https://github.com/NLCR/komplexni-validator/blob/master/README.md#sestavení-a-spuštění).
