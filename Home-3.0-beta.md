> **Verze 3.0-beta.** Tato stránka popisuje předběžné vydání 3.0-beta a může se ještě měnit. Pro aktuální verzi 2.9 platí [původní stránka](https://github.com/NLCR/komplexni-validator/wiki).

# Komplexní validátor
Komplexní validátor je nástroj Národní knihovny České republiky pro validaci digitalizačních balíčků (PSP/SIP) podle standardů **Definice metadatových formátů** (dále DMF). Kontroluje strukturu balíčku, soubor info.xml, METS, bibliografická metadata (MODS, Dublin Core), technická a administrativní metadata (MIX, PREMIS, copyrightMD), soubory ALTO a OCR TXT a pomocí externích nástrojů i obrazové, zvukové a e-publikační soubory. Výstupem je textový výpis a XML protokol.

Nástroj existuje jako grafická aplikace (GUI) ve verzích pro Windows, macOS a Linux a také jako aplikace pro příkazový řádek (CLI). Validovat lze jeden balíček (adresář nebo archiv ZIP) i skupinu balíčků v adresáři nebo v archivu ZIP.

## Aktuální verze
Tato wiki popisuje verzi **3.0**. Dokud finální verze 3.0 nevyjde, je ve stavu předvydání. Aktuální stav a soubory ke stažení jsou na stránce [vydání](https://github.com/NLCR/komplexni-validator/releases), změny jednotlivých verzí v [Přehledu změn](https://github.com/NLCR/komplexni-validator/wiki/Přehled-změn-3.0-beta).

## Co se validuje
Komplexní validátor validuje tyto typy dokumentů:
 * tištěné dokumenty: monografie a periodika,
 * zvukové dokumenty: gramofonové desky, fonografické válečky, kompaktní disky a zvukové dokumenty bez nosiče,
 * datové disky,
 * jednotky fondu (kartotéční lístky a výstřižky),
 * e-publikace: e-monografie, e-periodika a skládaná e-periodika (od verze 3.0, nahrazují samostatný Validátor e-publikací).

Typ dokumentu a verze DMF se určují z balíčku (METS `TYPE` a `metadataversion` v info.xml), verzi lze i vynutit. Aktuální tabulka podporovaných verzí DMF a výchozích verzí, které se použijí, když balíček verzi neuvádí, je v [README](https://github.com/NLCR/komplexni-validator#podporované-dmf), aby se seznam neudržoval na dvou místech. Celkem je v konfiguraci 39 fDMF: monografie 10, periodika 9, zvukové dokumenty 8, datové disky 1, jednotky fondu 2, e-monografie 4, e-periodika 4 a skládaná e-periodika 1.

## DMF
DMF jsou standardy v podobě PDF dokumentů, které popisují požadovanou a doporučenou strukturu balíčků, podobu strukturálních, popisných, technických a dalších metadat, obrazových a OCR dat apod. Standardy jsou dostupné na [standardy.ndk.cz](https://standardy.ndk.cz/).

## fDMF
Komplexní validátor zavádí tzv. **formalizované DMF** (dále fDMF), tedy DMF převedené na formální technickou specifikaci. Komplexní validátor tak validuje balíček podle konkrétní fDMF. Validátor vybere vhodnou fDMF podle obsahu balíčku, lze ale uživatelsky vynutit validaci podle zvolené verze.

Každé verzi DMF odpovídá jeden adresář v [validatorConfig/fDMF](https://github.com/NLCR/komplexni-validator/tree/master/modules/sharedModule/src/main/resources/nkp/pspValidator/shared/validatorConfig/fDMF).

### Obsah fDMF
 * _rules.xml_ – seznam validačních pravidel rozdělených do sekcí
 * _patterns.xml_ – seznam „vzorů“, oproti kterým se vyhodnocují typicky názvy souborů
 * _variables.xml_ – seznam „proměnných“, které se společně se vzory používají ve validačních pravidlech
 * _namespaces.xml_ – seznam použitých jmenných prostorů XML pro jednotlivé formáty (METS, MODS, Dublin Core, ALTO, Copyright MD, MIX, PREMIS apod.)
 * adresář _xsd_ – XSD soubory pro validaci metadat podle XML Schema
 * adresář _biblioProfiles_ – metadatové profily pro validaci popisných metadat MODS a Dublin Core, rozdělené podle úrovně popisu, typu popisované entity a použitých katalogizačních pravidel (RDA/AACR2)
 * adresář _techProfiles_ – metadatové profily pro validaci technických metadat (MIX, PREMIS)
 * adresář _metsProfiles_ – metadatové profily pro základní validace METS záznamů; většina validačních pravidel týkajících se METS se týká struktury souborů a dat v nich, což je nad možnosti jazyka metadatových profilů, proto se zde kontrolují jen základní věci jako hlavičky METS a ostatní validace jsou ve vlastních pravidlech
 * adresář _binaryFileProfiles_ – profily pro validaci výstupů externích nástrojů, které kontrolují binární soubory (obrazy, zvuk, PDF a EPUB)

## Konfigurace validátoru
Komplexní validátor obsahuje další konfiguraci, která je společná pro validace podle všech fDMF. Je v adresáři [validatorConfig](https://github.com/NLCR/komplexni-validator/tree/master/modules/sharedModule/src/main/resources/nkp/pspValidator/shared/validatorConfig):
 * adresář _dictionaries_ – slovníky používané ve validačních pravidlech, tedy výčty povolených hodnot, např. kódy institucí (SIGLA) nebo kódy jazyků podle ISO 639-2
 * adresář _functions_ – definice validačních a vyhodnocovacích funkcí. Validační funkce se používají ve validačních pravidlech (rules.xml), kde dostávají na vstupu proměnné, vzory a konstantní hodnoty. Vyhodnocovací funkce vyhodnocují proměnné a vzory na základě jiných proměnných, vzorů a obsahu validovaného balíčku.
 * adresář _xsd_ – XSD soubory pro validaci samotné konfigurace, např. _fdmfConfig.xsd_ (soubory rules.xml, patterns.xml a variables.xml), _metadataProfile.xsd_ (metadatové profily) a _binaryFileProfile.xsd_ (profily binárních souborů)
 * [externalUtils.xml](https://github.com/NLCR/komplexni-validator/blob/master/modules/sharedModule/src/main/resources/nkp/pspValidator/shared/validatorConfig/externalUtils.xml) – definice detekce verze, spuštění a čtení výstupů externích nástrojů (ImageMagick, JHOVE, Jpylyzer, Kakadu, MP3val, shntool, Checkmate, veraPDF, EPUBCheck) a seznam ověřených verzí nástrojů
 * [metadata_profile_example_mods.xml](https://github.com/NLCR/komplexni-validator/blob/master/modules/sharedModule/src/main/resources/nkp/pspValidator/shared/validatorConfig/metadata_profile_example_mods.xml) – příklad metadatového profilu s popisem všech možností jazyka na konkrétních příkladech

## Úpravy konfigurace validátoru a fDMF
Komplexní validátor byl navrhován tak, aby byly validace rozšiřitelné a upravovatelné bez velkých zásahů do zdrojového kódu. Uživatel může pro testovací a jiné účely konfiguraci upravovat, zejména:
### pro celý validátor
 * upravovat existující slovníky a přidávat nové
 * upravovat _externalUtils.xml_, což dává smysl, když je potřeba se přizpůsobit nové verzi externího nástroje, například pokud se změnil výstup nástroje pro zjištění verze

Nelze naopak přidávat a upravovat validační a vyhodnocovací funkce v functions/validationFunctions.xml a functions/evaluationFunctions.xml. Funkce jsou tam popsány jen za účelem dokumentace, reálně musí být implementovány v Javovém kódu.

### v rámci fDMF
 * upravovat metadatové profily pro popisná a technická metadata
 * upravovat profily pro validaci binárních souborů externími nástroji
 * upravovat a přidávat pravidla, proměnné a vzory v rules.xml

Vlastní konfigurace musí obsahovat soubor `manifest.properties` se stejnou hlavní verzí, jakou má aplikace (podrobnosti v [README](https://github.com/NLCR/komplexni-validator#konfigurace-validace)). Konfiguraci z verze 2.x validátor 3.x odmítne hned při spuštění.

## Použití
 * [Instalace](https://github.com/NLCR/komplexni-validator/wiki/Instalace-3.0-beta) – instalace GUI a CLI a externích nástrojů
 * [Validace](https://github.com/NLCR/komplexni-validator/wiki/Validace-3.0-beta) – validace z příkazového řádku (CLI)
 * [Validace přes GUI](https://github.com/NLCR/komplexni-validator/wiki/Validace-přes-GUI-3.0-beta) – validace v grafické aplikaci
 * [Build](https://github.com/NLCR/komplexni-validator/wiki/Build-3.0-beta) – sestavení ze zdrojových kódů
 * [Přehled změn](https://github.com/NLCR/komplexni-validator/wiki/Přehled-změn-3.0-beta) – změny jednotlivých verzí
 * [README](https://github.com/NLCR/komplexni-validator#readme) – podporované DMF, externí nástroje a jejich ověřené verze, sestavení a CLI
 * [Vydání](https://github.com/NLCR/komplexni-validator/releases) – instalační soubory a poznámky k vydání
 * [Issues](https://github.com/NLCR/komplexni-validator/issues) – hlášení chyb a dotazy
 * [Standardy digitalizace](https://standardy.ndk.cz/) – DMF a další standardy

## Vývoj
Vývoj probíhá pod záštitou [Národní knihovny České republiky](http://www.nkp.cz/).

Software je licencován pod otevřenou licencí Apache License 2.0. Zdrojové kódy, instalační balíky, dokumentace apod. jsou veřejně dostupné na [webu projektu](https://github.com/NLCR/komplexni-validator).
