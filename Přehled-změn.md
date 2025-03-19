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










