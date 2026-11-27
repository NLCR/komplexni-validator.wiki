> **Verze 3.0-beta.** Dokumentace předběžného vydání 3.0-beta (e-publikace, nové grafické rozhraní, nové externí nástroje) je na samostatných stránkách: [úvod](https://github.com/NLCR/komplexni-validator/wiki/Home-3.0-beta), [instalace](https://github.com/NLCR/komplexni-validator/wiki/Instalace-3.0-beta), [validace přes GUI](https://github.com/NLCR/komplexni-validator/wiki/Validace-p%C5%99es-GUI-3.0-beta), [validace z příkazové řádky](https://github.com/NLCR/komplexni-validator/wiki/Validace-3.0-beta), [přehled změn](https://github.com/NLCR/komplexni-validator/wiki/P%C5%99ehled-zm%C4%9Bn-3.0-beta). Stránky bez označení popisují aktuální verzi 2.9.

# Komplexní validátor
Komplexní validátor je softwarový nástroj určený pro validaci digitalizačních balíčků (PSP/SIP) podle standardů **Definice metadatových formátů** (dále DMF). 
Nástroj existuje jako grafická aplikace (GUI) ve verzích pro MacOS, Windows a Linux a také jako aplikace pro příkazový řádek (CLI). 
Validovat lze buď jeden balíček jako adresář či zip archiv, nebo skupinu balíčků v adresáři/zipu.

## DMF
DMF jsou standardy v podobě PDF dokumentů, které  popisují požadovanou a doporučenou strukturu balíčků, podobu strukturálních, popisných, technických a dalších metadat, obrazových a OCR dat apod.
Standardy DMF jsou dostupné na http://www.ndk.cz/standardy-digitalizace/metadata, s odkazy na další standardy digitalizace http://www.ndk.cz/standardy-digitalizace.
## fDMF
Komplexní validátor zavádí tzv. **formalizované DMF** (dále fDMF), tedy DMF převedené na formální technickou specifikaci. Komplexní validátor tak validuje balíček podle konkrétní fDMF. Validátor je schopen vybrat vhodnou fDMF podle obsahu balíčku, lze ale uživatelsky vynutit validaci podle zvolené fDMF. 
Aktuální podoby fDMF jsou dostupné zde: https://github.com/NLCR/komplexni-validator/tree/master/sharedModule/src/main/resources/nkp/pspValidator/shared/validatorConfig/fDMF

### Obsah fDMF
 * _rules.xml_ - seznam validačních pravidel rozdělených do sekcí
 * _patterns.xml_ - seznam "vzorů" oproti kterým jsou vyhodnocovány typicky názvy souborů
 * _variables.xml_ - seznam "proměnných", které se společně se vzory používají ve validačních pravidlech
 * _namespaces.xml_ - seznam použitých jmenných prostorů xml pro jednotlivé formáty (METS, MODS, Dublin Core, ALTO, Copyright MD, MIX, PREMIS, apod.)
 * adresár _xsd_ - obsahuje xsd soubory pro validace metadat podle XML Schema 
 * adresář _biblioProfiles_ - obsahuje soubory metadatových profilů pro validace popisných metadat MODS a Dublin Core, profily jsou rozděleny podle úrovně popisu (issue/volume u periodik), typu popisované entity (cartographic/sheetmusic u monografií) a podle použitých katalogizačních pravidel (RDA/AACR2).
 * adresář _techProfiles_ - obsahuje soubory metadatových profilů pro validace technických metadat (MIX, PREMIS)
 * adresář _metsProfiles_ - obsahuje soubory metadatových profilů pro základní validace METS záznamů, nicméně většina validačních pravidel zahrnující METS se týká struktury souborů a dat v nich, což je nad možnosti jazyka metadatových profilů, proto se zde kontrolují jen základní věci typu hlaviček METS a většina ostatních validací je ve vlastních pravidlech
 * adresář _jpeg2000Profiles_ - profily pro validace výstupů nástrojů třetích stran pro kontrolu obrazových dat (imageMagick, jhove, jpylyzer, kakadu) ve verzích pro archivní a uživatelské kopie obrázků

## Konfigurace validátoru
Komplexní validátor obsahuje další konfiguraci, která je společná pro validace přes všechny fDMF, ta je dostupná na:
https://github.com/NLCR/komplexni-validator/tree/master/sharedModule/src/main/resources/nkp/pspValidator/shared/validatorConfig
Obsah:
 * adresář _dictionaries_ - obsahuje slovníky používané ve validačních pravidlech, slovník zde znamená výčet povolených hodnot, např. kódy institucí (SIGLA) nebo kódy jazyků podle ISO 639-2
 * adresář _functions_ - obsahuje definice validačních a vyhodnocovacích funkcí. Validační funkce se používají ve validačních pravidlech (rules.xml), kde dostávají na vstupu proměnné, vzory a konstantní hodnoty. Vyhodnocovací funkce vyhodnocují proměnné a vzory na základě jiných proměnných, vzorů a samotného obsahu validovaného balíčku.
 * adresář _xsd_ - obsahuje XSD soubory pro validace samotných fDMF, tedy:
   * _fdmfConfig.xsd_ - validace základního jazyka validátorů (soubory rules.xml, patterns.xml a variables.xml)
   * _metadataProfile.xsd_ - validace metadatových profilů (soubory v adresářích biblioProfiles, metsProfiles, techProfiles)
   * _j2kProfile.xsl_ - validace profilů pro validace výstupů nástrojů třetích stran pro kontrolu obrazových dat ([dosud neimplementováno](https://github.com/NLCR/komplexni-validator/issues/62))
 * adresář _fDMF_ - samotné definice fDMF
  * _imageUtils.xml_ - definice detekce verze, spuštění a získání výstupů nástrojů třetích stran pro validaci obrazových dat. 
  * _metadata_profile_example_mods.xml_ - příklad metadatového profilu s popisem všech možností jazyka na konkrétních příkladech

## Úpravy přes změnu konfigurace validátoru a fDMF
Komplexní validátor byl navrhován tak, aby byly validace obecně rozšiřitelné a upravovatelné bez nutnosti velkého zásaho do zdrojového kódu validátoru. Uživatel pro testovací a jiné účely může konfiguraci validátoru upravovat, zejména:
### pro celý validátor
 * upravovat existující slovníky
 * přidávat nové slovníky
 * upravovat _imageUtils.xml_, což dává smysl v případech, kdy je potřeba se přizpůsobit nové verzi nástroje třetí strany pro validaci obrázků, například pokud se změnil proud, do kterého nástroj vypisuje výsledky, jinak vypadá výpis nástroje pro zjištění verze apod.

Nelze naopak přidávat a upravovat validační a vyhodnocovací funkce v functions/validationFunctions.xml a functions/evaluationFunctions.xml. Funkce jsou tam popsány jen za účelem dokumentace funkcí a jejich parametrů, realně musí být funkce implementovány v Javovém kódu.  

### v rámci fDMF
 * upravovat metadatové profily pro popisná metadata
 * upravovat profily pro validace obrazových dat nástroji třetích stran
 * upravovat a přidávat pravidla, promměnné a vzory v rules.xml  

## Podporované DMF / existující fDMF
Komplexní validátor v aktuální verzi (1.6) umožňuje validovat podle následujících aktuálních standardů DMF:
* DMF Monografie 1.2
  * DMF: http://www.ndk.cz/standardy-digitalizace/DMFmonografDok_12.pdf
  * fDMF: https://github.com/NLCR/komplexni-validator/tree/master/sharedModule/src/main/resources/nkp/pspValidator/shared/validatorConfig/fDMF/monograph_1.2
* DMF Periodika 1.6 http://www.ndk.cz/standardy-digitalizace/DMFperiodika_16.pdf
  * DMF: http://www.ndk.cz/standardy-digitalizace/DMFmonografDok_12.pdf
  * fDMF: https://github.com/NLCR/komplexni-validator/tree/master/sharedModule/src/main/resources/nkp/pspValidator/shared/validatorConfig/fDMF/periodical_1.6

Dále lze validovat podle starších verzí DMF:
* DMF Monografie 1.0
  * DMF: http://www.ndk.cz/standardy-digitalizace/DMFmonografie10.pdf
  * fDMF: https://github.com/NLCR/komplexni-validator/tree/master/sharedModule/src/main/resources/nkp/pspValidator/shared/validatorConfig/fDMF/monograph_1.0
* DMF Periodika 1.4 
  * DMF: http://www.ndk.cz/standardy-digitalizace/DMFperiodika14.pdf
  * fDMF: https://github.com/NLCR/komplexni-validator/tree/master/sharedModule/src/main/resources/nkp/pspValidator/shared/validatorConfig/fDMF/periodical_1.4



## Vývoj
Vývoj probíhá pod záštitou [Národní knihovny České republiky](http://www.nkp.cz/).

Software je licencován pod otevřenou licencí Apache lincence 2.0. Zdrojové kódy, instalační balíky, dokumentace apod. jsou veřejně dostupné na [webu projektu](https://github.com/NLCR/komplexni-validator).