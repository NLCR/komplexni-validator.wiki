# Komplexní validátor
Komplexní validátor je softwarový nástroj určený pro validaci digitalizačních balíčků (PSP/SIP) podle standardů **Definice metadatových formátů** (dále DMF). 





## DMF a fDMF
### DMF
DMF jsou standardy zhmotněné v podobě PDF dokumentů popisujícími požadovanou a doporučenou strukturu balíčků v podobě souborů, strukturálních, popisných, technických a dalších metadat, obrazových a OCR dat apod.
Standardy DMF jsou dostupné na http://www.ndk.cz/standardy-digitalizace/metadata, s případnými odkazy na další standardy http://www.ndk.cz/standardy-digitalizace.
### fDMF
Komplexní validátor zavádí tzv. **formalizované DMF** (dále fDMF), tedy DMF převedené na formální technickou specifikaci. Komplexní validátor tak validuje balíček podle konkrétní fDMF. Validátor je schopen vybrat vhodnou fDMF podle obsahu balíčku, lze ale uživatelsky vynutit validaci podle zvolené fDMF. 

#### Obsah fDMF
 * _rules.xml_ - seznam validačních pravidel rozdělených do sekcí
 * _patterns.xml_ - seznam "vzorů" oproti kterým jsou vyhodnocovány typicky názvy souborů
 * _variables.xml_ - seznam "proměnných", které se společně se vzory používají ve validačních pravidlech
 * _namespaces.xml_ - seznam použitých jmenných prostorů xml pro jednotlivé formáty (METS, MODS, Dublin Core, ALTO, Copyright MD, MIX, PREMIS, apod.)
 * adresár _xsd_ - obsahuje xsd soubory pro validace metadat podle XML Schema 
 * adresář _biblioProfiles_ - obsahuje soubory metadatových profilů pro validace popisných metadat MODS a Dublin Core, profily jsou rozděleny podle úrovně popisu (issue/volume u periodik), typu popisované entity (cartographic/sheetmusic u monografií) a podle použitých katalogizačních pravidel (RDA/AACR2).
 * adresář _techProfiles_ - obsahuje soubory metadatových profilů pro validace technických metadat (MIX, PREMIS)
 * adresář _metsProfiles_ - obsahuje soubory metadatových profilů pro základní validace METS záznamů, nicméně většina validačních pravidel zahrnující METS se týká struktury souborů a dat v nich, což je nad možnosti jazyka metadatových profilů, proto se zde kontrolují jen základní věci typu hlaviček METS a většina ostatních validací je ve vlastních pravidlech
 * adresář _jpeg2000Profiles_ - profily pro validace výstupů nástrojů třetích stran pro kontrolu obrazových dat (imageMagick, jhove, jpylyzer, kakadu) ve verzích pro archivní a uživatelské kopie obrázků



### Podporované DMF / existující fDMF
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