> **Verze 3.0-beta.** Tato stránka popisuje předběžné vydání 3.0-beta a může se ještě měnit. Pro aktuální verzi 2.9 platí [původní stránka](https://github.com/NLCR/komplexni-validator/wiki/P%C5%99ehled-zm%C4%9Bn).

> **Co se změnilo proti 3.0-beta.** Stránky označené příponou 3.0-beta popisují vždy nejnovější předběžnou verzi 3.0, nyní 3.0-beta2. Změny proti 3.0-beta jsou v prvním oddílu níže, ostatní oddíly popisují verzi 3.0 jako celek (u některých položek je už zahrnut stav 3.0-beta2).

## Verze 3.0-beta2 ##
Změny proti 3.0-beta. Vydáno 8. 12. 2026, [vydání 3.0-beta2](https://github.com/NLCR/komplexni-validator/releases/tag/v3.0-beta2).
 * **Změny, které mohou změnit výsledek validace:**
   * Externí nástroje: nástroj, který soubor nezkontroloval (spadl, nespustil se, nebo o souboru nic nevypsal), se hlásí jednou chybou „nástroj … soubor nezkontroloval“ s úryvkem výstupu, ne řadou hlášek u jednoho souboru ([issue #32](https://github.com/NLCR/komplexni-validator/issues/32)). Počet a text hlášek se tak mění u nečitelných a prázdných souborů.
   * E-publikace: název balíčku, který neodpovídá identifikátorům intelektuální entity (`PSP_ID_DERIVED_FROM_IE_ID`), je nově chyba, dříve varování ([issue #276](https://github.com/NLCR/komplexni-validator/issues/276)). E-periodikum pojmenované podle UUID titulu místo čísla je tedy nově nevalidní.
   * E-publikace: duplicitní identifikátory v záznamech `dmdSec` (`MODS_IDENTIFIERS_NO_DUPLICATES_ACROSS_DMDSECS`, `DC_IDENTIFIERS_NO_DUPLICATES_ACROSS_DMDSECS`) jsou nově chyba, dříve varování ([issue #275](https://github.com/NLCR/komplexni-validator/issues/275)).
   * E-publikace: zrušena samostatná kontrola tvaru UUID u `dc:identifier` (varování „identifikátor … typu uuid nemá hodnotu ve formátu UUID“); vadnou hodnotu v MODS hlásí profil MODS ([issue #258](https://github.com/NLCR/komplexni-validator/issues/258)).
   * Profily MIX archivní kopie (všechny fDMF): element `TargetData` se kontroluje na správném místě pod `ImageAssessmentMetadata` a hodnota `targetType` podle schématu MIX (`external`, `internal`). Správně umístěný `TargetData` s chybějící povinnou částí nebo jinou hodnotou `targetType` je nově chyba; balíčky bez `TargetData` se nemění ([issue #271](https://github.com/NLCR/komplexni-validator/issues/271)).
   * Periodika 2.0 a monografie 2.0 až 2.2: identifikátor z INFO, který chybí v MODS nejvyšší úrovně, je varování místo chyby, takže takový balíček může být validní ([issue #250](https://github.com/NLCR/komplexni-validator/issues/250)).
 * Identifikátory v e-publikacích: v e-monografiích 3.1, e-periodikách 2.6 a skládaných e-periodikách 1.3 už typ `titleid` není omezen výčtem hodnot a pravidlo `INFO_IDENTIFIERS_MATCH_TOP_LEVEL_MODS_IDENTIFIERS` kontroluje, že identifikátory z `info.xml` jsou i mezi identifikátory MODS nejvyšší úrovně ([issue #240](https://github.com/NLCR/komplexni-validator/issues/240)). Pravidlo se ve všech fDMF jmenuje `INFO_IDENTIFIERS_…` (dříve s překlepem `INFO_INDENTIFIERS_…`); kdo zpracovává protokoly strojově, ať upraví název.
 * CLI: protokol vznikne i tehdy, když z adresáře nejde určit typ a verzi DMF (chybí nebo je zdvojený soubor METS či INFO, některý z nich není well-formed, METS má neznámý typ, pro zjištěnou verzi není fDMF). Element `fdmf` má typ „Neurčeno“, protokol obsahuje jednu chybu s důvodem, návratový kód zůstává 1 a validace skupiny balíčků pokračuje dalším balíčkem ([issue #186](https://github.com/NLCR/komplexni-validator/issues/186)). Hlášky o nezvalidovaném balíčku mají za „Chyba:“ mezeru.
 * Windows: cesty k balíkům smějí obsahovat znaky mimo znakovou sadu systému, výjimky jsou popsány na stránce [Instalace](https://github.com/NLCR/komplexni-validator/wiki/Instalace-3.0-beta). Opraveno zpracování názvů souborů se zvláštními znaky na Windows.
 * Nový vzhled GUI: modrý pruh s nabídkou, modré hlavičky dialogů s bílou ikonou a nová ikona aplikace. Barvy nabídek, tlačítek a zvýraznění pro ovládání z klávesnice odpovídají jedné paletě, dotazy v Nastavení mají velikost podle obsahu.
 * GUI: nabídky se jmenují **Validace**, **Výsledky**, **Nastavení** a **Nápověda**; položky Výsledků začínají slovesem, export souhrnu skupiny do CSV je ve Výsledcích a nápověda se otevírá položkou „Nápověda na webu“. Nová položka **Validace → Zavřít validaci** vrátí hlavní okno po dokončené, zrušené nebo neúspěšné validaci na úvodní obrazovku. Klávesa Esc zavře okno O aplikaci a v okně Externí nástroje funguje jako Pokračovat. Dialogy se otevírají nad oknem, ze kterého se otevírají, i když je připojeno více monitorů.
 * Dokumentace: wiki doplněna o distribuce Javy s JavaFX pro spuštění z jaru ([issue #39](https://github.com/NLCR/komplexni-validator/issues/39)) a o stav externích nástrojů a e-publikací.

## Verze 3.0 ##
Verze 3.0 je ve stavu předvydání (3.0-beta2); finální vydání viz [vydání](https://github.com/NLCR/komplexni-validator/releases). Úplné poznámky k vydání jsou u příslušného vydání na GitHubu.
 * Začleněn Validátor e-publikací: nové typy dokumentů e-monografie (2.3, 2.4, 3.0, 3.1), e-periodika (2.3, 2.4, 2.5, 2.6) a skládaná e-periodika (1.3), v CLI i GUI. Zkratky pro volby verze DMF: `emo`, `epe`, `sep` (volby `emon`, `eper`, `comper` z Validátoru e-publikací se přijímají jako zastaralé aliasy). Opravy převzaté z issues Validátoru e-publikací: [issue #258](https://github.com/NLCR/komplexni-validator/issues/258), [issue #262](https://github.com/NLCR/komplexni-validator/issues/262), [issue #263](https://github.com/NLCR/komplexni-validator/issues/263), [issue #264](https://github.com/NLCR/komplexni-validator/issues/264), [issue #265](https://github.com/NLCR/komplexni-validator/issues/265), [issue #266](https://github.com/NLCR/komplexni-validator/issues/266), [issue #267](https://github.com/NLCR/komplexni-validator/issues/267), [issue #268](https://github.com/NLCR/komplexni-validator/issues/268), [issue #269](https://github.com/NLCR/komplexni-validator/issues/269)
 * Nové GUI: jeden dialog „Nová validace“ pro adresář, soubor ZIP i skupinu balíků (také v jednom souboru ZIP), „Validovat znovu“ ([issue #87](https://github.com/NLCR/komplexni-validator/issues/87)), výsledky ve třech panelech s filtrem a s průběhem validace, Nastavení v jednom okně se záložkami, externí nástroje jako tabulka, změna adresáře konfigurace, nová ikona aplikace ([issue #272](https://github.com/NLCR/komplexni-validator/issues/272)). Dialog „Sumarizace výsledků“ je zrušen, jeho obsah je v horní liště hlavního okna.
 * Nové externí nástroje veraPDF (validace PDF/A) a EPUBCheck (validace EPUB): CLI `--verapdf-path`, `--epubcheck-path`, `--disable-verapdf`, `--disable-epubcheck`, GUI Nastavení → Externí nástroje. Nástroje nejsou součástí instalátorů, instalují se zvlášť (viz [Instalace](https://github.com/NLCR/komplexni-validator/wiki/Instalace-3.0-beta)).
 * Změny chování externích nástrojů: nedostupný nástroj se hlásí jednou informací „nástroj … není dostupný“ místo chyby u každého souboru, nástroj, který soubor nezkontroloval (pád, neobvyklý návratový kód, nebo ve výstupu chybí údaj, že soubor zpracoval, například když ho nenajde nebo nepřečte), už neprojde bez hlášky a hlásí se jednou chybou, na Windows smí cesta k balíku obsahovat znaky mimo znakovou sadu systému a znaky `&`, `%`, `^` (výjimky viz [Instalace](https://github.com/NLCR/komplexni-validator/wiki/Instalace-3.0-beta)), validátor označuje verze nástrojů, které nebyly ověřeny (ověřené řady jsou v README), a sám nastavuje cestu ke knihovnám nástrojů (Kakadu) na macOS a Linuxu.
 * Změna chování: velikost písmen v odkazech na soubory v metadatech balíčku (`FLocat`, `item`, `checksum`, `mainmets` v info.xml, cesty v souboru md5) se kontroluje na všech systémech stejně. Na Windows a macOS se tak u balíčků s odkazy, které se liší velikostí písmen od skutečných názvů, nově objeví chyby, které dosud hlásil jen Linux.
 * Změny úrovně hlášek: nevalidní info.xml proti XSD je varování (dříve chyba), u zvukových dokumentů jsou kontroly, které DMF uvádí jen jako doporučení (např. rozlišení 300 PPI u obrazových kopií obalů a nosičů), varování místo chyby.
 * Další opravy: archivní kopie zvuku se kontroluje nástroji pro WAV ([issue #104](https://github.com/NLCR/komplexni-validator/issues/104)), OCR u zvuku je nepovinné podle DMF, ALTO 2.x se validuje proti schématu 2.0 nebo 2.1, CLI skončí kódem 1, když pro zjištěný typ a verzi DMF neexistuje fDMF.
 * Rychlost: načítá se konfigurace jen pro typ a verzi DMF použitou v balíčku, takže spuštění CLI u malých balíků je dvakrát až třikrát rychlejší; validace skupiny balíků načte konfiguraci a zjistí nástroje jednou ([issue #166](https://github.com/NLCR/komplexni-validator/issues/166)).
 * Instalátory: Windows aplikace i spustitelný soubor se jmenují „Komplexní validátor“ (`Komplexní validátor.exe`). Windows instalátor novější verze nahradí starší i mezi předvydáními; **instalátor verze 3.0 (i předvydání) odinstaluje nainstalovanou verzi 2.9.** Grafické aplikace 2.9 a 3.0 používají stejný soubor s nastavením; kdo je chce mít vedle sebe, dá verzi 3.0 vlastní soubor s nastavením (portable zip, do `app\Komplexní validátor.cfg` přidat řádek `java-options=-Dkv.configFile=<cesta>\config.properties`). (viz [Instalace](https://github.com/NLCR/komplexni-validator/wiki/Instalace-3.0-beta)).
 * Konvence verzí: `3.0-alpha`, `3.0-alpha2`, `3.0-beta`, `3.0-rc1`, `3.0`, `3.0.1` ([issue #248](https://github.com/NLCR/komplexni-validator/issues/248)). Verzi konfigurace nově nese soubor `manifest.properties` v adresáři konfigurace; atribut `validatorVersion` byl ze souborů konfigurace odstraněn. Validátor 3.x načte jen konfiguraci 3.x a konfiguraci z verze 2.x odmítne hned při spuštění se srozumitelnou hláškou.

## Verze 2.9 ##
Vydáno 8. 11. 2026, [vydání 2.9](https://github.com/NLCR/komplexni-validator/releases/tag/v2.9).
 * Podpora DMF Jednotky fondu 0.2 (nová konfigurace `fund_unit_0.2`, verze 0.1 zůstává): [issue #243](https://github.com/NLCR/komplexni-validator/issues/243)
 * GUI: umístění konfigurace validace a nastavení podle způsobu spuštění (instalovaná a portable aplikace ukládají nastavení a logy do adresáře uživatele, nastavení z verze 2.8 se převezme)
 * Instalátory: Windows instalátor bez práv správce, instalátor dmg pro macOS na Apple Silicon (oba nepodepsané), sestavení jednou úlohou `jpackage`: [issue #251](https://github.com/NLCR/komplexni-validator/issues/251)
 * Oprava kontroly duplicitních identifikátorů ve všech DMF: [issue #190](https://github.com/NLCR/komplexni-validator/issues/190)
 * Kontrola registrace URN:NBN v Resolveru: odolnější vůči neúplným a neplatným odpovědím, čtení odpovědi v UTF-8 ([issue #202](https://github.com/NLCR/komplexni-validator/issues/202))
 * Opravy: [issue #245](https://github.com/NLCR/komplexni-validator/issues/245) (`premis:agentType` `hardware`), [issue #254](https://github.com/NLCR/komplexni-validator/issues/254), [issue #256](https://github.com/NLCR/komplexni-validator/issues/256), [issue #257](https://github.com/NLCR/komplexni-validator/issues/257), [issue #218](https://github.com/NLCR/komplexni-validator/issues/218), opravy profilů MIX ve všech DMF a datových disků 0.1

## Verze 2.8 ##
Vydáno 16. 10. 2026, [vydání 2.8](https://github.com/NLCR/komplexni-validator/releases/tag/v2.8) (předvydání: [2.8-beta](https://github.com/NLCR/komplexni-validator/releases/tag/v2.8-beta)).
 * Podpora nového druhu fDMF – Jednotky fondu 0.1 (kartotéční lístky a výstřižky), METS `TYPE` `Clipping`, `Clipping index` a `Card index`; CLI `--preferred-dmf-fdu-version` a `--forced-dmf-fdu-version`
 * Validace ALTO proti schématu podle verze (2.x, 3.x, 4.x), zapnuto u Jednotek fondu 0.1, Monografie 2.2 a 2.3, Periodika 2.1 a 2.2 a Zvuku 0.3 až 1.0
 * Kontrola URN:NBN v Resolveru rozšířena o jednotky fondu, nový parametr `--urnnbn-resolver-url` (a `--urnnbn-resolver-allow-http`)
 * Výchozí verze DMF při automatické detekci: Monografie 2.3 a Periodika 2.2
 * GUI: dialogy validace v dvousloupcovém uspořádání, výška dialogů omezena na viditelnou plochu obrazovky
 * Namespace XML protokolu změněn na `pspValidator/2.8/validationProtocol`
 * Opravy: přiřazování profilů podle prefixu ID dmdSec, hlášky s textem „null“, pád kontroly identifikátorů při prázdném seznamu, zvuk 0.3 až 1.0 bez adresáře ALTO
 * Dokumentace README.md a ALTO.md, postup vydání release.md

## Verze 2.7 ##
Vydáno 24. 6. 2026, [vydání 2.7](https://github.com/NLCR/komplexni-validator/releases/tag/v2.7) (předvydání: [2.7-beta](https://github.com/NLCR/komplexni-validator/releases/tag/v2.7-beta) a [2.7-beta2](https://github.com/NLCR/komplexni-validator/releases/tag/v2.7-beta2)).
 * Podpora nových fDMF: Monografie 2.3, Periodika 2.2, Zvuky 1.0 (včetně nových typů dokumentů „zvukový disk“ a „zvukový dokument bez nosiče“)
 * Kontrola identifikátorů v `<titleid>` souboru info.xml vůči identifikátorům na titulové úrovni: [issue #159](https://github.com/NLCR/komplexni-validator/issues/159)
 * Obohacení sémantiky a reorganizace XML validačních reportů pro možnost agregace: [issue #201](https://github.com/NLCR/komplexni-validator/issues/201)
 * XML report i pro částečné validace `VALIDATE_METADATA_BY_PROFILE`: [issue #205](https://github.com/NLCR/komplexni-validator/issues/205)
 * XSD pro XML validační report: [issue #211](https://github.com/NLCR/komplexni-validator/issues/211)
 * Duplicitní identifikátory jsou nově hlášeny jako chyba: [issue #224](https://github.com/NLCR/komplexni-validator/issues/224); revize chybových hlášek u atributu `authority` v MODS: [issue #230](https://github.com/NLCR/komplexni-validator/issues/230)
 * Opravy chyb: [issue #13](https://github.com/NLCR/komplexni-validator/issues/13), [issue #203](https://github.com/NLCR/komplexni-validator/issues/203), [issue #220](https://github.com/NLCR/komplexni-validator/issues/220), [issue #222](https://github.com/NLCR/komplexni-validator/issues/222), [issue #223](https://github.com/NLCR/komplexni-validator/issues/223)

## Verze 2.6.1 ##
Vydáno 7. 11. 2025, [vydání 2.6.1](https://github.com/NLCR/komplexni-validator/releases/tag/v2.6.1) (předvydání: [2.6.1-beta](https://github.com/NLCR/komplexni-validator/releases/tag/v2.6.1-beta)).
 * Opravy: [issue #103](https://github.com/NLCR/komplexni-validator/issues/103), [issue #206](https://github.com/NLCR/komplexni-validator/issues/206), [issue #207](https://github.com/NLCR/komplexni-validator/issues/207), [issue #208](https://github.com/NLCR/komplexni-validator/issues/208), [issue #210](https://github.com/NLCR/komplexni-validator/issues/210), [issue #212](https://github.com/NLCR/komplexni-validator/issues/212), [issue #213](https://github.com/NLCR/komplexni-validator/issues/213), [issue #214](https://github.com/NLCR/komplexni-validator/issues/214), [issue #216](https://github.com/NLCR/komplexni-validator/issues/216)
 * Přidána sigla ABH308

## Verze 2.6 ##
 * Podpora nového druhu fDMF - digitální disky (verze 0.1)

## Verze 2.5 ##
 * Podpora nových fDMF (mono 2.2, perio 2.1)
 * Oprava issues: 
[issue #181](https://github.com/NLCR/komplexni-validator/issues/181), [issue #183](https://github.com/NLCR/komplexni-validator/issues/183), [issue #187](https://github.com/NLCR/komplexni-validator/issues/187), [issue #188](https://github.com/NLCR/komplexni-validator/issues/188), [issue #189](https://github.com/NLCR/komplexni-validator/issues/189)

## Verze 2.4.2 ##
 * opravy chyb: [issue #170](https://github.com/NLCR/komplexni-validator/issues/170), [issue #158](https://github.com/NLCR/komplexni-validator/issues/158), [issue #154](https://github.com/NLCR/komplexni-validator/issues/154), [issue #149](https://github.com/NLCR/komplexni-validator/issues/149), [issue #140](https://github.com/NLCR/komplexni-validator/issues/140), [issue #138](https://github.com/NLCR/komplexni-validator/issues/138), [issue #167](https://github.com/NLCR/komplexni-validator/issues/167)
 * vypnuta nefunkční pravidla v [issue #151](https://github.com/NLCR/komplexni-validator/issues/151), [issue #157](https://github.com/NLCR/komplexni-validator/issues/157) a [issue #162](https://github.com/NLCR/komplexni-validator/issues/162)
 * vyřešeno [issue #179](https://github.com/NLCR/komplexni-validator/issues/179)

## Verze 2.4 ##
 * podpora DMF Monografie 2.1
 * podpora DMF Periodika 2.0
 * různé opravy

## Verze 2.3 ##
 * podpora DMF Monografie 2.0
 * podpora DMF Periodika 1.9
 * podpora DMF Zvuky gramofonové desky 0.4
 * podpora DMF Zvuky gramofonové desky 0.5
 * podpora DMF Zvuky fonografické válečky 0.3
 * kontrola kódování souborů txt a alto (UTF-8): #137
 * větší validace identifikátorů: #136
 * do CLI přidána akce BUILD_MINIFIED_PACKAGE pro výrobu zmenšeného balíku: #59
 * GUI: filtrování zobrazených chyb u pravidel: #131 
 * větší strukturalizace xml logu: #135
 * různé opravy

## Verze 2.2.1 ##
 * doplněna kontrola hodnot v mets:metsHdr/@LASTMODDATE a mets:metsHdr/CREATEDATE
 * doplněna kontrola hodnot v mods:recordCreationDate a mods:recordChangeDate
 * doplněna kontrola hodnot pro mods:identifier[@type='uuid']
 * oprava [issue #130](https://github.com/NLCR/komplexni-validator/issues/130)
 * validace podle metadatových profilů:
   * hláška INFO při nenalezení nepovinného elementu
   * hláška INFO při nenalezení nepovinného atributu
   * zahrnutí errorMessage v chybových hláškách
 * drobné změny v GUI

## Verze 2.2 ##
 * podpora DMF Monografie 1.4
 * podpora DMF Periodika 1.8
 * opravy chyb: #127, #126, #110, #123, #117, #122, #106, #99, #102, ...
 * drobná rozšíření: #86

## Verze 2.1.1 ##
 * Úpravy metadatových profilů
## Verze 2.1 ##
* Změny v GUI
  * Dialog O aplikaci obsahuje informaci o umístění adresáře s konfigurací Validátoru a tlačítko pro otevření adresáře
* Úpravy metadatových profilů
  * [issue #84](https://github.com/NLCR/komplexni-validator/issues/84) - úprava povolených hodnot v mods:physicalDescription/mods:form/@authority
* fDMF Zvuk 0.3
  * přidána podpora pro nový typ DMF
  * doplněna integrace externích nástrojů pro validaci zvukový dat (MP3val, shntool, Checkmate)

## Verze 2.0 ##
* fDMF
  * podpora DMF Monografie 1.3
  * podpora DMF Monografie 1.3.1
  * podpora DMF Monografie 1.3.2
  * podpora DMF Periodika 1.7
  * podpora DMF Periodika 1.7.1
* Změny v GUI
  * přidána možnost validace PSP balíčku v podobě souboru ZIP
  * přidána možnost aktualizovat slovníky ze serveru, zatím použita pro slovník/seznam identifikátorů institucí Sigla
  * nově nastavitelná úroveň popisu textového logu s výsledkem validace
  * přidáno nastavení, které validační sekce nebudou vyhodnoceny, ale přeskočeny
  * opravy chyb
* Validace
  * přidána kontrola identifikátorů URN:NBN oproti [Rezolveru URN:NBN](http://resolver.nkp.cz) přes [CZIDLO](https://github.com/NLCR/CZIDLO) API 

* Úpravy metadatových profilů
  * [issue #73](https://github.com/NLCR/komplexni-validator/issues/73)
  * [issue #74](https://github.com/NLCR/komplexni-validator/issues/74)

* Ostatní
  * Opravy chyb
  * Sjednocení terminologie (vždy _metadatové profily_, nadále se nepoužívá pojem _validační šablona_)
  * Doplnění a sjednocení jmenných prostorů a xsd pro konfigurační soubory dmf, metadatové profily, profily jp2k
  * Změna zápisu "pattern" v konfiguračních souborech - odstraněna nadbytečná úroveň expressions 

## Verze 1.7 ##
 * Opravy chyb
 * Úpravy metadatových profilů
   * [issue #56](https://github.com/NLCR/komplexni-validator/issues/56): V PREMIS se kontroluje odkazování z (ID=OBJ_003) na archivní kopii (OBJ_002) namísto primární sken (ID=OBJ_001). 
   * [issue #48](https://github.com/NLCR/komplexni-validator/issues/48): Úprava povinnosti atributu type elementu mods:name.
   * [issue #47](https://github.com/NLCR/komplexni-validator/issues/47): Chyba v profilu nesprávně způsobovala v určitých případech chybovou hlášku pro element mods:namePart bez atributu type.
   * [issue #53](https://github.com/NLCR/komplexni-validator/issues/53) a [issue #42](https://github.com/NLCR/komplexni-validator/issues/42): Upraveny povolené hodnoty typů stránek ve fyzických strukturálních mapách. 
   * [issue #41](https://github.com/NLCR/komplexni-validator/issues/41): U fyzických strukturálních map se nekontroluje obsah atributu TYPE elementu div pro monografii/periodikum, protože DMF nevyžaduje konkrétní hodnoty.
   * [issue #45](https://github.com/NLCR/komplexni-validator/issues/45): Pro přílohy Monografie není nadále dc:creator povinný (fDMF Monografie 1.2).
   * [issue #57](https://github.com/NLCR/komplexni-validator/issues/57): Kontrolují se hlavičky mets:metsHdr
   * [issue #64](https://github.com/NLCR/komplexni-validator/issues/64): Zrušení validace hodnoty color-space nástroji jpylyzer a jhove
* Změny v GUI
   * [issue #5](https://github.com/NLCR/komplexni-validator/issues/5): Přidaná možnost zastavit prováděnou validaci a to přes hlavní menu: `Validace -> Zrušit probíhající validaci`

## Verze 1.6 ##
 * Opravy chyb
 * Úpravy metadatových profilů
    * dočasně zakomentována kontrola plnění atributu Type s hodnotou periodical (pro DMF 1.6), issue #41
    * element dc:source nově nepovinný, issue #40
    * element linkingEventIdentifier pro archivační kopie (PS) opět nepovinný
    * validace obrazových dat, počet komponent může být jen 1 nebo 3

## Verze 1.5 ##
 * Validace fyzických a logických strukturálních map
 * Úpravy profilů pro technická metadata
 * Úpravy profilů pro bibliografická metadata
 * Změny CLI
   * nelze nadále vynutit typ DMF (Monografie/Periodikum) přes parametr _--dmf-type_, ten se vždy zjišťuje z dat PSP balíku.
   * parametr --dmf-version nahrazen parametry _--prefer-dmf-mon-version_, _--prefer-dmf-per-version_, _--force-dmf-mon-version_ a _--force-dmf-per-version_.
   * možnost validovat adresář, nebo zip obsahující více PSP balíků
   * možost validovat PSP balík nejen jako adresář, ale i zabalený v ZIP souboru

## Verze 1.4 ##
 * Opravy chyb
 * Úpravy profilů pro MODS, Dublin Core.
 * Validace CopyrightMD oproti metadatovému profilu
 * Validace technických metadat (PREMIS, MIX)

## Verze 1.3 ##
 * Aplikace přejmenována z _Psp Validátor_ na _Komplexní validátor_ 
 * Drobné úpravy jpeg2000 profilů

### Validace bibliografických metadat ###
 * Úpravy profilů pro MODS, Dublin Core.
 * Úpravy validačního enginu.
  * nové atributy _ignoreUnexpectedChildElements_ a _ignoreUnexpectedAttributes_ elementu _element_
  * nový element _recommendedContent_ jako alternativa k _expectedContent_, která způsobuje WARNING namísto ERROR

## Verze 1.2 ##
* Validace bibliografických dat (Dublin Core, MODS) oproti XSD a vlastním metadatovým profilům.
* Validace ALTO podle XSD.
* Opravy chyb.
* Validace PREMIS a MIX technických metadat podle XSD.
* Validace autorskoprávních metadat CopyrightMD podle XSD.

## Verze 1.1 ##
### fDMF ###
* Doplněna specifikace Periodika 1.4
* Doplněna specifikace Monografie 1.0
* Ignoruje se jmenný prostor při získávání dat ze souboru INFO
* Úpravy zařazení do úrovní chyb ERROR, WARNING

### GUI ###
* Dialog "Sumarizace výsledků validace" je dostupný z menu (Sumarizace -> Sumarizace výsledků proběhlé validace)
* Opravy chyb

## Verze 1.0 ##
První veřejná verze










