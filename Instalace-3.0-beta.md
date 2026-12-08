> **Verze 3.0-beta.** Tato stránka popisuje předběžné vydání 3.0-beta a může se ještě měnit. Pro aktuální verzi 2.9 platí [původní stránka](https://github.com/NLCR/komplexni-validator/wiki/Instalace).

> **Co se změnilo proti 3.0-beta.** Doplněno, které distribuce Javy obsahují JavaFX pro spuštění z jaru ([issue #39](https://github.com/NLCR/komplexni-validator/issues/39)). U externích nástrojů je popsáno, jaké cesty a názvy souborů smějí obsahovat na Windows (znaky mimo znakovou sadu systému, `&`, `%`, `^`, výjimky). Přehled všech změn je na stránce [Přehled změn](https://github.com/NLCR/komplexni-validator/wiki/Přehled-změn-3.0-beta).

Instalační soubory jsou ke stažení v sekci [releases](https://github.com/NLCR/komplexni-validator/releases). Tato stránka popisuje Komplexní validátor 3.0; návod pro verzi 2.9 je na stránce [Instalace](https://github.com/NLCR/komplexni-validator/wiki/Instalace).

# Aplikace pro terminál/příkazový řádek (CLI) #
Soubor `KomplexniValidatorCLI-<verze>.zip` obsahuje adresář `validatorConfig` a soubor `KomplexniValidatorCLI.jar`. Adresář [validatorConfig](https://github.com/NLCR/komplexni-validator/tree/master/modules/sharedModule/src/main/resources/nkp/pspValidator/shared/validatorConfig) obsahuje formalizovaná pravidla pro jednotlivé verze DMF a konfiguraci sdílenou napříč verzemi, jako jsou kontrolované slovníky a definice spouštění a čtení výstupů externích nástrojů.
`KomplexniValidatorCLI.jar` je samotná aplikace pro příkazový řádek, potřebuje Javu 17 nebo novější.

Instalace spočívá pouze v rozbalení archivu. Informace o možnostech spuštění jsou na stránce [Validace](https://github.com/NLCR/komplexni-validator/wiki/Validace-3.0-beta) a v [README](https://github.com/NLCR/komplexni-validator#readme).

# Grafická aplikace (GUI)
Instalátory a portable verze obsahují vlastní Javu, na počítači tedy Java nainstalovaná být nemusí. Nejsou podepsané: Windows SmartScreen při prvním spuštění zobrazí varování (zvolit „Více informací“ a „Přesto spustit“), macOS stažený soubor zablokuje (aplikaci povolit v Nastavení → Soukromí a zabezpečení → „Přesto otevřít“).
### Windows 64b
Stáhněte a spusťte `KomplexniValidatorGUI-<verze>_Windows_x86_64_installer.exe`. Instalátor nepotřebuje práva správce, aplikaci nainstaluje pro přihlášeného uživatele do `%LOCALAPPDATA%\KomplexniValidator` a aplikace se spouští ze seznamu programů v nabídce Start. Bez instalace: rozbalte `KomplexniValidatorGUI-<verze>_Windows_x86_64_portable.zip` a spusťte `Komplexní validátor.exe`.
### Linux 64b
Stáhněte a rozbalte `KomplexniValidatorGUI-<verze>_Linux_x64_portable.zip`. Aplikace se spouští souborem `bin/KomplexniValidator`.
### macOS (OS X) 64b
Pro Mac s procesorem Apple Silicon stáhněte `KomplexniValidatorGUI-<verze>_macOS_AppleSilicon_installer.dmg`, otevřete ho a aplikaci přetáhněte do složky Aplikace. Pro Mac s procesorem Intel instalátor není, použijte balík pro ostatní platformy.
### Ostatní
Pro ostatní platformy lze použít balík `KomplexniValidatorGUI-<verze>.zip`, který neobsahuje Javu. Po rozbalení se spouští následovně:
```
java -jar KomplexniValidatorGUI.jar
```
Je potřeba Java 17 nebo novější s JavaFX (jar obsahuje knihovny JavaFX jen pro Linux).
#### Poznámka
Když Java neobsahuje JavaFX, aplikace se nespustí a Java ohlásí chybějící třídy JavaFX. Řešením je Java s JavaFX, například Liberica JDK ve variantě „Full“ nebo Azul Zulu v sestavě s JavaFX (Temurin JavaFX neobsahuje), případně doinstalování JavaFX. To může pro některé linuxové distribuce s OpenJDK vypadat následovně (pro verzi 3.0 neověřeno):
```
apt-get install openjfx
```
Pro Arch Linux:
```
pacman -S java-openjfx
```
# Instalace nástrojů pro validaci obrazových/zvukových souborů
Validátor využívá externí nástroje pro kontroly obrazových (JPEG 2000), zvukových (WAV, MP3) a e-publikačních (PDF, EPUB) souborů. Všechny nástroje jsou volitelné: bez nástroje se kontroly souborů, které ho potřebují, přeskočí a protokol to uvede.

**Podporované a ověřené verze nástrojů** se vedou na jednom místě, v README repozitáře: [Podporované verze nástrojů](https://github.com/NLCR/komplexni-validator/blob/master/README.md#podporovan%C3%A9-verze-n%C3%A1stroj%C5%AF). Tam je i to, co znamená neověřená verze a jaké jsou minimální požadavky. Tato stránka popisuje jen instalaci. Nástroje stahujte z oficiálních stránek projektů uvedených níže; instalátory nejsou součástí repozitáře ani vydání validátoru.

Kam zadat nástroj: v GUI v okně Nastavení → Externí nástroje tlačítkem „Nastavit cestu…“ (stejnou tabulku ukazuje i dialog Externí nástroje při startu aplikace), v CLI parametrem `--<nástroj>-path`, např. `--jhove-path`. Zadává se vždy **adresář**, ve kterém je spustitelný soubor nástroje (u každého nástroje v oddílu „Nastavení pracovního adresáře“). Bez zadané cesty se nástroj hledá v PATH; výjimkou je EPUBCheck, u něhož se bez cesty hledá `epubcheck.jar` v pracovním adresáři.

Cesty k nástrojům i k balíkům smějí obsahovat mezery a českou diakritiku. Na Windows smí cesta k balíku obsahovat i znaky mimo znakovou sadu systému (například řecká nebo ruská písmena) a znaky `&`, `%` a `^`. Výjimky, u kterých validace ohlásí u souboru jednu chybu: síťová cesta (`\\server\…`) se znakem mimo znakovou sadu u nástrojů JHOVE a veraPDF, cesta delší než 260 znaků u nástrojů Jpylyzer, Kakadu, shntool, MP3val a Checkmate, a soubor, jehož vlastní název obsahuje znak mimo znakovou sadu systému (nástrojům JHOVE, veraPDF a EPUBCheck se takový soubor nepředá, Kakadu, shntool a MP3val ho neotevřou; Jpylyzer, ImageMagick a Checkmate ho přečtou) nebo (u JHOVE a veraPDF) znak `& | < > ^ % "`. Nástroje samotné ukládejte do cest bez znaků mimo znakovou sadu systému.

Volání nástrojů a čtení jejich výstupu definuje soubor [externalUtils.xml](https://github.com/NLCR/komplexni-validator/blob/master/modules/sharedModule/src/main/resources/nkp/pspValidator/shared/validatorConfig/externalUtils.xml), který je součástí konfigurace validátoru. Výstup nástroje se může mezi verzemi lišit (viz např. [#52](https://github.com/NLCR/komplexni-validator/issues/52)); proto validátor u verze mimo ověřené řady upozorní (v GUI „neověřená verze“, v protokolu jedna informace u pravidel, která nástroj používají) a validace běží dál.

Návody označené „ověřeno“ byly vyzkoušeny při přípravě verze 3.0 (Windows 11, macOS na Apple Silicon, Linux: Debian 13 a Ubuntu 24.04); ostatní postupy vycházejí z dokumentace projektů.

Linux: příkazy níže jsou pro Debian a Ubuntu (`sudo`, nebo jako root). veraPDF, EPUBCheck a Kakadu z oficiálních instalátorů a archivů v PATH nejsou, jejich adresář je proto potřeba zadat. Příklad pro veraPDF a EPUBCheck: `--verapdf-path /opt/verapdf --epubcheck-path /opt/epubcheck-5.4.0` (v GUI Nastavení → Externí nástroje). Důvod: instalátor veraPDF dává program do zadaného adresáře mimo `PATH` (jinak CLI hlásí `Cannot run program "verapdf"`) a EPUBCheck se bez cesty hledá jako `epubcheck.jar` v pracovním adresáři. Nástroje z balíčků distribuce jsou v `/usr/bin`, v `PATH` tedy jsou.

Výpis CLI a kódování: na Linuxu spouštějte validátor s UTF-8 locale, například `LANG=C.UTF-8 java -jar KomplexniValidatorCLI.jar …` (nebo `cs_CZ.UTF-8`). V locale `C` nebo `POSIX` (kontejner, služba, cron) se česká diakritika ve výpisu zobrazí jako otazníky a Java nenajde ani balík, jehož cesta obsahuje diakritiku. Výpis (ne cesty) opraví i volba `-Dstdout.encoding=UTF-8` (ověřeno s Javou 21); `-Dfile.encoding=UTF-8` samotná nestačí. XML protokol (`--xml-protocol-file`) je v UTF-8 vždy, bez ohledu na locale.
## JHOVE
Stránka projektu: https://jhove.openpreservation.org/, instalátory: https://software.openpreservation.org/releases/jhove/.

JHOVE je aplikace v Javě, potřebuje nainstalovanou Javu 8 nebo novější (Debian, Ubuntu: např. `sudo apt install openjdk-21-jdk-headless`). Instalace probíhá stejně pro všechny platformy:
 * stáhněte instalátor `jhove-installer-<verze>.jar` (starší verze se jmenují `jhove-xplt-installer-<verze>.jar`),
 * spusťte ho dvojklikem nebo příkazem `java -jar jhove-installer-<verze>.jar`,
 * pokračujte podle pokynů instalátoru a zvolte instalační adresář.

Ověřeno na Windows, macOS a Linuxu s verzí 1.34.0. Na Linuxu jde instalátor spustit i bez dotazů, s instalačním adresářem v souboru voleb:
```
curl -LO https://software.openpreservation.org/releases/jhove/1.34/jhove-installer-1.34.0.jar
printf 'INSTALL_PATH=/opt/jhove-1.34.0\n' > jhove.properties
sudo java -jar jhove-installer-1.34.0.jar -options jhove.properties
/opt/jhove-1.34.0/jhove --version
```
Na Linuxu lze použít i balíček distribuce: `sudo apt install jhove` dává v Debianu 13 a Ubuntu 24.04 verzi 1.28.0 (ověřeno, výsledky stejné jako s 1.34.0; příkaz `/usr/bin/jhove`). Debian 12 balíček nenabízí a Ubuntu 22.04 má verzi 1.20.1, která nestačí; tam jen instalátor.

Informace o vlastním buildu JHOVE: https://github.com/openpreserve/jhove
### Nastavení pracovního adresáře
Adresář, který obsahuje soubor `jhove.bat` (Windows), nebo `jhove` (Linux, macOS), tedy instalační adresář. Např. `C:\Program Files\jhove` pro Windows, `/opt/jhove-1.34.0` pro Linux s instalátorem, `/usr/bin` pro Linux s balíčkem distribuce.
## Jpylyzer
Stránka projektu: https://jpylyzer.openpreservation.org/ (návod k instalaci: https://jpylyzer.openpreservation.org/installation.html), vydání: https://github.com/openpreserve/jpylyzer/releases.

Validátor potřebuje Jpylyzer řady 2.x (výstup verze 1.x nepřečte) a spouští ho příkazem `jpylyzer` (Windows `jpylyzer.exe`). Spouštění skriptu `jpylyzer.py` přes Python, popsané ve starších verzích této stránky, s dnešní konfigurací validátoru nefunguje.

 * **Windows** (ověřeno): stáhněte `jpylyzer_<verze>_win64.zip` a rozbalte ho do požadovaného adresáře. Zip obsahuje adresář `jpylyzer` se souborem `jpylyzer.exe`. Python není potřeba.
 * **macOS** (ověřeno): Jpylyzer se instaluje z PyPI do virtuálního prostředí Pythonu 3, např. `python3 -m venv ~/jpylyzer` a `~/jpylyzer/bin/pip install jpylyzer`. Příkaz `jpylyzer` je pak v `~/jpylyzer/bin`. Projekt uvádí i instalaci nástrojem `uv` (`uv tool install jpylyzer`) nebo `pipx` (neověřeno).
 * **Linux** (ověřeno s balíkem `.deb` 2.2.1 na Debianu 13 a Ubuntu 24.04): balík `opf-jpylyzer_<verze>_all.deb` ze stránky vydání je pro všechny architektury (čistý Python):
   ```
   curl -LO https://github.com/openpreserve/jpylyzer/releases/download/2.2.1/opf-jpylyzer_2.2.1_all.deb
   sudo apt install ./opf-jpylyzer_2.2.1_all.deb
   ```
   Příkaz `jpylyzer` je pak v `/usr/bin`. Instalace z PyPI jako na macOS (`uv tool install jpylyzer`, `pipx install jpylyzer`) neověřena. Balíčky `jpylyzer` v distribucích bývají starší (Debian 12 a 13 mají 2.1.0).

Ověření instalace: `jpylyzer --version` vypíše číslo verze.
### Nastavení pracovního adresáře
Adresář, který obsahuje soubor `jpylyzer.exe` (Windows), nebo příkaz `jpylyzer` (Linux, macOS). Např. `C:\Program Files\jpylyzer` pro Windows, `~/jpylyzer/bin` pro macOS s instalací do virtuálního prostředí, `/usr/bin` pro Linux s balíkem `.deb`.
## ImageMagick
Stránka projektu: https://imagemagick.org/, ke stažení: https://imagemagick.org/download/.

ImageMagick musí umět dekódovat JPEG 2000. Ověření: ve výpisu `magick -version` (na Linuxu a macOS `convert -version`) musí řádek `Delegates` obsahovat `jp2`. ImageMagick bez podpory JPEG 2000 validátor najde, ale u každého souboru JP2 hlásí chybu.
### Windows
Ověřeno: stáhněte instalátor `ImageMagick-<verze>-Q16-HDRI-x64-dll.exe` ze stránky https://imagemagick.org/download/ (odkazuje na vydání na GitHubu) a spusťte ho; instalace vyžaduje práva správce. Volbu „Add application directory to your system path“ můžete nechat zapnutou (pak se adresář ve validátoru zadávat nemusí), nebo ji vypnout a adresář zadat. Bezobslužně jde ImageMagick nainstalovat i přes winget (`winget install ImageMagick.ImageMagick`). Oficiální sestavení pro Windows JPEG 2000 umí. Validátor na Windows volá `magick.exe`, potřebuje tedy ImageMagick 7.
### macOS
Ověřeno: instalace přes [Homebrew](https://brew.sh/), a to formule `imagemagick-full`:

```
brew install imagemagick-full
```

Běžná formule `imagemagick` JPEG 2000 neumí. Formule `imagemagick-full` se nepřidává do PATH, adresář je proto potřeba zadat (viz níže). Instalace přes MacPorts (`sudo port install ImageMagick`) nebyla pro verzi 3.0 ověřena.
### Ostatní (Unix, Linux, atd.)
Na Linuxu instalace z balíčků distribuce: `sudo apt install imagemagick` (Debian, Ubuntu). Validátor volá příkazy `convert` a `identify`. Podporu JPEG 2000 ověřte podle `convert -version` (řádek `Delegates` s `jp2`).
 * **ImageMagick 7** (Debian 13 dává 7.1.1-43): ověřeno, funguje bez výhrad.
 * **ImageMagick 6.9** (Ubuntu 22.04 a 24.04, Debian 12; Ubuntu 24.04 dává 6.9.12-98): ověřeno, funguje z PATH i se zadaným adresářem `/usr/bin`. Spuštěný z PATH hlásí chyby pod názvem programu `identify-im6.q16`, validátor od verze 3.0 je zachytí stejně jako u ImageMagicku 7 (starší verze validátoru je nezachytí, tam adresář `/usr/bin` zadejte výslovně).

Oficiální AppImage obsahuje jen příkaz `magick`, s validátorem na Linuxu tedy nejspíš nefunguje (neověřeno).
### Nastavení pracovního adresáře
Adresář, který obsahuje soubor `magick.exe` (Windows), nebo soubory `identify` a `convert` (Linux, macOS, ostatní). Např. `C:\Program Files\ImageMagick-7.1.2-Q16-HDRI` pro Windows, `$(brew --prefix imagemagick-full)/bin` (typicky `/opt/homebrew/opt/imagemagick-full/bin`) pro macOS s Homebrew, `/usr/bin` pro Linux.
## **Kakadu**
Stránka výrobce: https://kakadusoftware.com/, ke stažení: https://kakadusoftware.com/documentation-downloads/downloads/.

Kakadu je komerční software (Kakadu Software Pty Ltd). Pro jeho použití je potřeba licence od výrobce, nebo demo, které výrobce nabízí ke stažení pro Windows, macOS a Linux (64 bit, přes formulář na stránce ke stažení). Nástroj je volitelný: soubory JPEG 2000 kontrolují i JHOVE, Jpylyzer a ImageMagick.

Podmínky použití dema podle stránky výrobce (citace, https://kakadusoftware.com/documentation-downloads/downloads/, staženo 23. 11. 2026):

> The executables available here are made available for demonstration purposes only. Neither the author, Professor Taubman, nor Kakadu Software Pty Ltd accept any liability arising from their use or re-distribution. These may not be deployed in any system, project nor used to compress or decompress imagery other than to demonstrate the software. You need to contact the Kakadu Team if you wish to use these executables in your library, business or in any other manner.

> You are free to trial these executables and even to re-distribute them, so long as such use or re-distribution is accompanied with this copyright notice and is not for commercial gain. These are for provided for demonstration purposes only and any other use requires a licence from Kakadu Software Pty Ltd.

Zda podmínky dovolují konkrétní použití, posuďte sami; v případě pochybností se obraťte na výrobce.

Stav ověření: Kakadu je ověřené na všech třech platformách na sestaveních ze zdrojového SDK výrobce (s licencí), ověřené řady jsou v README ([Podporované verze nástrojů](https://github.com/NLCR/komplexni-validator/blob/master/README.md#podporovan%C3%A9-verze-n%C3%A1stroj%C5%AF)). Demo binárky výrobce ověřené nejsou na žádné platformě. Při sestavení ze SDK lze od verze 8.5 sestavit program staticky (proměnná `KDU_STATIC_BUILD=1` při překladu), pak nepotřebuje žádné knihovny. Soubor, který Kakadu nemůže otevřít (neexistuje, není čitelný, nebo na Windows cesta obsahuje znak mimo znakovou sadu systému), validátor u pravidla Kakadu hlásí jako chybu.
### Windows
Demo pro Windows 64 bit stáhněte ze stránky ke stažení a nainstalujte. Výrobce upozorňuje, že předchozí verzi dema je třeba nejdřív odinstalovat. S demem neověřeno, ověřeno s vlastním sestavením Kakadu SDK 7.9, 8.5 a 8.7 (u dynamického sestavení stačí knihovny DLL vedle `kdu_expand.exe`).
### Linux
Demo pro Linux 64 bit stáhněte ze stránky ke stažení a rozbalte do požadovaného adresáře. S demem neověřeno; ověřené řady (vlastní sestavení Kakadu SDK, Debian 13) jsou v tabulce v README, [Podporované verze nástrojů](https://github.com/NLCR/komplexni-validator/blob/master/README.md#podporovan%C3%A9-verze-n%C3%A1stroj%C5%AF). Řada 8.2 na Linuxu nevyhovuje: při vícevláknovém dekódování hlásí i u bezvadných souborů falešnou chybu („System is entering deadlock“). Knihovny dodané s nástrojem (adresář `lib/<platforma>` vedle `bin/<platforma>`, nebo přímo vedle programu) si validátor najde sám, stačí zadat adresář s programem `kdu_expand`; proměnnou `LD_LIBRARY_PATH` není potřeba nastavovat (ověřeno s dynamicky sestaveným Kakadu 8.1, knihovna vedle programu).
### macOS
Demo pro macOS stáhněte ze stránky ke stažení; podle výrobce se instaluje do `/Library/Kakadu`. Neověřeno s demem, ověřeno s vlastním sestavením Kakadu SDK 8.5 a 8.7. Knihovny dodané s nástrojem (adresář `lib/<platforma>` vedle `bin/<platforma>`, nebo přímo vedle programu) si validátor najde sám, stačí zadat adresář s programem `kdu_expand`; proměnnou `DYLD_LIBRARY_PATH` není potřeba nastavovat.
### Nastavení pracovního adresáře
Adresář, který obsahuje soubor `kdu_expand.exe` (Windows), nebo `kdu_expand` (Linux, macOS). Např. `C:\Program Files\Kakadu` pro Windows. Kakadu v PATH obvykle není, adresář je proto potřeba zadat.

# Nástroje pro kontrolu e-publikací (PDF, EPUB)

## veraPDF
veraPDF kontroluje soubory PDF v e-publikacích (validace PDF/A). Je to aplikace v Javě, potřebuje Javu 8, 11, 17 nebo 21.

Stránka projektu: https://verapdf.org/, instalátory: https://software.verapdf.org/releases/.
### Windows
Ověřeno: stáhněte instalátor `verapdf-installer.zip` ze stránky s instalátory, rozbalte ho a spusťte `verapdf-install.bat`, případně `java -jar verapdf-izpack-installer-<verze>.jar`. Pokračujte podle pokynů instalátoru. Instalační adresář obsahuje soubor `verapdf.bat`.
### macOS
Ověřeno: instalace přes [Homebrew](https://brew.sh/):

```
brew install verapdf
```

Spustitelný soubor `verapdf` je pak v adresáři `$(brew --prefix)/bin` (typicky `/opt/homebrew/bin` na Apple Silicon, `/usr/local/bin` na Intelu). Alternativně lze použít instalátor stejně jako na Linuxu.

Poznámka: `verapdf --version` vypisuje verzi aplikační části, která se může lišit od verze formule Homebrew (např. formule 1.30.2 vypíše `veraPDF 1.30.0`); jde o stejnou instalaci a validátor s ní pracuje správně.
### Linux
Ověřeno (1.30.4, Debian 13 a Ubuntu 24.04): stáhněte a rozbalte `verapdf-installer.zip` ze stránky s instalátory a spusťte instalátor `java -jar verapdf-izpack-installer-<verze>.jar` (v terminálu, případně s volbou `-console`). Bez dotazů jde instalovat se souborem voleb:
```
curl -LO https://software.verapdf.org/releases/verapdf-installer.zip
unzip verapdf-installer.zip
printf 'INSTALL_PATH=/opt/verapdf\n' > verapdf.properties
sudo java -jar verapdf-greenfield-*/verapdf-izpack-installer-*.jar -options verapdf.properties
/opt/verapdf/verapdf --version
```
Instalační adresář (zde `/opt/verapdf`) obsahuje spustitelný soubor `verapdf`; v PATH není, adresář je proto potřeba zadat.
### Nastavení pracovního adresáře
Adresář, který obsahuje spustitelný soubor `verapdf.bat` (Windows), nebo `verapdf` (Linux, macOS). Např. `C:\Program Files\veraPDF` pro Windows, `$(brew --prefix)/bin` pro macOS s Homebrew. V CLI se zadává parametrem `--verapdf-path`.
## EPUBCheck
EPUBCheck kontroluje soubory EPUB v e-publikacích.

Pro spuštění EPUBCheck musí být v proměnné PATH program `java` (Java 8 nebo novější). Validátor EPUBCheck spouští příkazem `java -jar <adresář>/epubcheck.jar`, kde `java` je program z PATH, nikoli Java, ve které běží samotný validátor. Pokud `java` v PATH chybí (typicky u GUI z instalátoru, které má vlastní přibalenou Javu), EPUBCheck se ohlásí jako nedostupný a je potřeba Javu doinstalovat a přidat do PATH.

Stránka projektu: https://github.com/w3c/epubcheck, ke stažení: https://github.com/w3c/epubcheck/releases.
### Windows
Ověřeno: ze stránky vydání stáhněte soubor `epubcheck-<verze>.zip` a rozbalte ho do požadovaného adresáře. Instalace spočívá jen v rozbalení. Výsledný adresář (např. `C:\Tools\epubcheck-5.4.0`) obsahuje `epubcheck.jar` a podadresář `lib`. Cesta smí obsahovat mezery.
### macOS
Ověřeno: instalace přes [Homebrew](https://brew.sh/):

```
brew install epubcheck
```

Adresář s `epubcheck.jar` je `$(brew --prefix epubcheck)/libexec`. Nezadávejte `$(brew --prefix)/bin`: je tam jen spouštěcí skript `epubcheck` bez `epubcheck.jar`. Alternativně lze použít zip archiv stejně jako na Linuxu.
### Linux
Ověřeno (5.4.0, Debian 13 a Ubuntu 24.04): ze stránky vydání stáhněte `epubcheck-<verze>.zip` a rozbalte, např. `curl -LO https://github.com/w3c/epubcheck/releases/download/v5.4.0/epubcheck-5.4.0.zip` a `unzip epubcheck-5.4.0.zip -d ~/tools`. Výsledný adresář (např. `~/tools/epubcheck-5.4.0`) obsahuje `epubcheck.jar` a podadresář `lib`. Balíček `epubcheck` v Debianu (4.2.6) nestačí.
### Nastavení pracovního adresáře
Adresář, který obsahuje soubor `epubcheck.jar` (rozbalený zip, ne adresář se skriptem `epubcheck`). Např. `C:\Tools\epubcheck-5.4.0` pro Windows, `$(brew --prefix epubcheck)/libexec` pro macOS s Homebrew. V CLI se zadává parametrem `--epubcheck-path`.

# **Nástroje pro kontrolu zvukových souborů (WAV, mp3)**

## **MP3val**
Stránka projektu: https://mp3val.sourceforge.net/, ke stažení: https://sourceforge.net/projects/mp3val/files/.

Nástroj MP3val slouží k validaci formátu MP3 a k detekci možných poškození souborů MP3.
 * **Windows** (ověřeno): ze stránky ke stažení (adresář `mp3val 0.1.8`) stáhněte `mp3val-<verze>-bin-win32.zip` a rozbalte ho do požadovaného adresáře (zip nemá kořenový adresář, obsahuje `mp3val.exe`). Balík s grafickým rozhraním (`mp3val-bundle`, „with frontend“) není potřeba. Balík je 32bitový, na 64bitových Windows běží.
 * **macOS** (ověřeno): `brew install mp3val` ([Homebrew](https://brew.sh/)), příkaz je pak v `$(brew --prefix)/bin`.
 * **Linux** (ověřeno na Debianu 13 a Ubuntu 24.04, verze 0.1.8): `sudo apt install mp3val`, příkaz je pak v `/usr/bin`.
### Nastavení pracovního adresáře
Adresář, který obsahuje `mp3val.exe` (Windows), nebo `mp3val` (Linux, macOS). Na macOS s Homebrew `$(brew --prefix)/bin` (typicky `/opt/homebrew/bin`).
## **shntool**
Stránka projektu: http://shnutils.freeshell.org/shntool/ (jen HTTP).

Nástroj shntool slouží ke kontrole předepsaných hodnot u zvukových souborů ve formátu WAV (dle https://www.ndk.cz/standardy-digitalizace/standardy-pro-zvukova-data) a zároveň slouží pro detekci poškození zvukového souboru WAV.
 * **Windows** (ověřeno): na stránce projektu stáhněte zip pro Win32 (`shntool-<verze>.zip`) a rozbalte ho. Zip obsahuje adresář `shntool-<verze>` se souborem `shntool.exe`.
 * **macOS** (ověřeno): `brew install shntool` ([Homebrew](https://brew.sh/)), příkaz je pak v `$(brew --prefix)/bin`.
 * **Linux** (ověřeno na Debianu 13 a Ubuntu 24.04, verze 3.0.10): `sudo apt install shntool`, příkaz je pak v `/usr/bin`.
### Nastavení pracovního adresáře
Adresář, který obsahuje `shntool.exe` (Windows, adresář `shntool-<verze>` z rozbaleného zipu), nebo `shntool` (Linux, macOS). Na macOS s Homebrew `$(brew --prefix)/bin`.
## **Checkmate**
Stránka projektu: https://github.com/Sjord/checkmate, ke stažení: https://github.com/Sjord/checkmate/releases.

Nástroj Checkmate (příkaz `mpck`) slouží pro kontrolu předepsaných hodnot u zvukových souborů ve formátu MP3 (dle https://www.ndk.cz/standardy-digitalizace/standardy-pro-zvukova-data).
 * **Windows** (ověřeno): ze stránky vydání stáhněte `mpck.exe` (verze 0.22) a uložte ho do požadovaného adresáře. Přejmenování není potřeba. Jen u starší verze 0.21 se soubor jmenuje `mpck-0.21.exe` a je potřeba ho přejmenovat na `mpck.exe`.
 * **macOS** (ověřeno): `brew install mpck` ([Homebrew](https://brew.sh/)), příkaz je pak v `$(brew --prefix)/bin`.
 * **Linux**: v balíčcích Debianu ani Ubuntu není.
   * x86-64 (ověřeno na Debianu 13): ze stránky vydání stáhněte balík `mpck_<verze>_amd64.deb` a nainstalujte ho, např. `sudo apt install ./mpck_0.22-1_amd64.deb` (potřebuje `libc6` 2.34 nebo novější, tedy Debian 12, Ubuntu 22.04 a novější); příkaz `mpck` je pak v `/usr/bin`.
   * jiné architektury, např. arm64 (ověřeno na Debianu 13 a Ubuntu 24.04): sestavení ze zdrojového kódu, příkaz `mpck` je pak v `/usr/local/bin`:
     ```
     sudo apt install build-essential autoconf automake
     curl -L -o checkmate-0.22.tar.gz https://github.com/Sjord/checkmate/archive/refs/tags/v0.22.tar.gz
     tar xzf checkmate-0.22.tar.gz && cd checkmate-0.22
     autoreconf -fi && ./configure --prefix=/usr/local && make && sudo make install
     mpck -V
     ```
     Skript `autogen.sh` potřebuje navíc balíček `libtool`, `autoreconf -fi` stačí bez něj.
### Nastavení pracovního adresáře
Adresář, který obsahuje `mpck.exe` (Windows), nebo `mpck` (Linux, macOS). Na macOS s Homebrew `$(brew --prefix)/bin`, na Linuxu `/usr/bin` (balík `.deb`) nebo `/usr/local/bin` (sestavení ze zdroje).
