Instalační soubory jsou ke stažení v sekci [releases](https://github.com/NLCR/komplexni-validator/releases).

# Aplikace pro terminál/příkazový řádek (CLI) #
Soubor `KomplexniValidatorCLI-verze.zip` obsahuje adresář `validatorConfig` a soubor `KomplexniValidatorCLI-verze.jar`. Adresář [validatorConfig](https://github.com/NLCR/komplexni-validator/tree/master/sharedModule/src/main/resources/nkp/pspValidator/shared/validatorConfig) obsahuje formalizovaná pravidla pro jednotlivé verze DMF a konfiguraci sdílenou napříč verzemi, jako jsou kontrolované slovníky a definice spouštění a extrakcí výstupů externích nástrojů pro kontrolu obrazových dat.
`KomplexniValidatorCLI-verze.jar` je samotná aplikace pro příkazový řádek.

Instalace spočívá pouze v rozbalení archivu. Informace o možnostech spuštění jsou na stránce [Validace](https://github.com/NLCR/komplexni-validator/wiki/Validace).

# Grafická aplikace (GUI)
### Windows 64b
Stáhněte a spusťte soubor `KomplexniValidatorGUI-verze_Windows_x64.exe`. Instalátor skopíruje potřebné soubory a aplikaci bude možné spouštět přes seznam programů v hlavním menu Windows.
### Linux 64b
Stáhněte a rozbalte soubor `KomplexniValidatorGUI-verze_Linux-x64.zip`. Aplikace se spouští přes binární soubor KomplexniValidatorGUI v kořenovém adresáři.
### macOS (OS X) 64b
Stáhněte a spusťte instalátor `KomplexniValidatorGUI-verze_macOs_x64.dmg`.
### Ostatní
Pro ostarní platformy (zastaralé 32b OS a obecně všechno, na čem funguje Java) lze použít balík `KomplexniValidatorGUI-verze.zip`, který neobsahuje přibalené JRE. Po rozbalení se spouští následovně:
```
java -jar KomplexniValidatorGUI.jar
```
Opět je potřeba Java ve verzi 8.
#### Poznámka
Můžete se setkat s následující chybou:
```
Error: Could not find or load main class nkp.pspValidator.gui.Main
```
V tomto případě může být problém v chybějící komponentě javaFx. Řešením je její doinstalanace. Ta může, pro určité Linuxové distribuce a openJDK, vypadat následovně:
```
apt-get install openjfx
```
Pro Arch Linux:
```
pacman -S java-openjfx
```
# Instalace nástrojů pro validaci obrazových/zvukových souborů
Validátor využívá externí nástroje pro kontroly a validace obrazových (jpeg 2000) a zvukových (wav, mp3) souborů. Komunikace probíhá voláním CLI těchto nástrojů. Konfigurace této komunikace je definována v souboru [externalUtils.xml](https://github.com/NLCR/komplexni-validator/blob/master/sharedModule/src/main/resources/nkp/pspValidator/shared/validatorConfig/externalUtils.xml), který je součástí konfigurace Validátoru. 

Zde můžete CLI volání nástroje přizpůsobit, třeba proto, že v novější verzi nástroje došlo ke změnám CLI, ať už v názvech parametrů, nebo třeba v tom, do kterého výstupního proudu vypisuje nástroj výstup validace. V tom totiž bývají nástroje nekonzistentní, příkladem jpylyzer vrací informaci o své verzi (_jpylyzer --version_) do chybového výstupního proudu a výsledek validace (_jpylyzer jp2In SOUBOR_) do standardního výstupního proudu. Práce s výstupními proudy navíc může být nekonzistentní mezi platformami - třeba v dřívejších verzích imageMagick tento nástroj vypisoval výsledek validace (_identify SOUBOR_) na platformách Linux a Windows do chybového výstupního proudu a na platformě MacOS do standardního výstupního proudu.

V některých případech se výsledky validace mohou u různých verzí jednoho nástroje lišit, viz např. [#52]( https://github.com/NLCR/komplexni-validator/issues/52), je tedy možné, že některé nástroje bude třeba aktualizovat.
## JHOVE
Minimální podporovaná verze JHOVE je 1.28 (Platí pro Komplexní Validátor 2.4) 

Některé předchozí verze (starší, než 1.14) obsahovaly chybu, která se projevuje na OS Windows. Více zde: https://github.com/openpreserve/jhove/issues/32. 

Instalace probíhá stejně pro všechny platformy:
 * stáhnout jhove-xplt-installer-1.28.0.jar z této adresy: https://software.openpreservation.org/releases/jhove/1.28
 * spustit instalátor: `java -jar jhove-xplt-installer-1.28.0.jar`
 * pokračovat podle pokynů instalátoru

Předpokladem pro spuštění instalátoru je nainstalovaná java (verze 1.8)

Informace o vlastním buildu jhove: https://github.com/openpreserve/jhove
### Nastavení pracovního adresáře
Pokud Validátor nenachází JHOVE, je potřeba nastavit pracovní adresář obsahující soubor jhove.bat (Windows), nebo jhove (Linux, macOS). Např. C:\Program Files\jhove pro Windows.
## Jpylyzer
Na http://jpylyzer.openpreservation.org/installation.html jsou k dispozici instalátory pro Windows a pro Linuz Debian. Instalátory pro Windows jsou pouze zip archivy, celá instalace spočívá v rozbalení do požadované složky. 
Pro ostatní platformy je možné spustit Jpylyzer jako Python skript. Kromě instalace Pythonu je potřeba stáhnout a rozbalit zdrojové kódy konkrétní verze z https://github.com/openpreserve/jpylyzer/releases (Source code (zip) nebo Source code (tar.gz)). 
Více na http://jpylyzer.openpreservation.org/installation.html.
Další možností instalace je přes pip.

Doporučuje se používat verzi Jpylyzer 2.2.0, která byla otestována pro všechny platformy (pro Komplexní Validátor 2.4).

### Nastavení pracovního adresáře
Pokud Validátor nenachází Jpylyzer, je potřeba nastavit pracovní adresář obsahující soubor jpylyzer.exe (Windows), jplyzer (Debian, Ubuntu, apod.), nebo jpylyzer.py (ostatní). Např. C:\Program Files\jpylyzer pro Windows.
## ImageMagick
Na https://www.imagemagick.org/script/download.php jsou ke stažení instalátory.
### Windows
Stáhněte se instalátor z https://www.imagemagick.org/script/download.php#windows (kvůli [#52]( https://github.com/NLCR/komplexni-validator/issues/52) doporučujeme od verze ImageMagick-7.0.7-3-Q16-x64-dll.exe), případně jinou verzi (32b systém, staticky linkované knihovny). Spusťte instalátor a následujte instrukce.
### macOS
ImageMagick je možné instalovat přes [MacPorts](http://www.macports.org/) následovně:

```sudo port install ImageMagick```

Alternativně lze stáhnout archiv tar.gz z https://www.imagemagick.org/script/download.php#macosx a rozbalit.

### Ostatní (Unix, Linux, atd.)
Pro některé systémy je k dispozici instalátor (RedHat, CentOS, Solaris) https://www.imagemagick.org/script/download.php#unix. Pro ostatní platformy je potřeba instalovat ze zdrojových kódů dostupných na http://www.imagemagick.org/script/install-source.php.
### Nastavení pracovního adresáře
Pokud Validátor nenachází ImageMagick, je potřeba nastavit pracovní adresář obsahující soubor magick.exe (Windows), nebo soubory identify a convert (Linux, macOS, ostatní). Např. C:\Program Files\jhove pro Windows.
## **Kakadu**
Kakadu je placený sofware. Pro nekomerční účely lze použít demo dostupné na http://kakadusoftware.com/downloads/. 
### Windows
Pro 32b i 64b verzi Windows si stáhněte [KDU78_Demo_Apps_for_Win32_160226.msi_.zip](http://kakadusoftware.com/wp-content/uploads/2014/06/KDU78_Demo_Apps_for_Win32_160226.msi_.zip), rozbalte a spusťte msi instalátor.
### Linux
Stáhněte si [KDU78_Demo_Apps_for_Linux-x86-64_160226.zip](http://kakadusoftware.com/wp-content/uploads/2014/06/KDU78_Demo_Apps_for_Linux-x86-64_160226.zip), resp. [KDU78_Demo_Apps_for_Linux-x86-32_160226.zip](http://kakadusoftware.com/wp-content/uploads/2014/06/KDU78_Demo_Apps_for_Linux-x86-32_160226.zip) pro 32b systém a rozbalte do požadovaného adresáře.
### macOS
Stáhněte si [KDU78_Demo_Apps_for_OSX1011_160322.dmg_.zip](http://kakadusoftware.com/wp-content/uploads/2014/06/KDU78_Demo_Apps_for_OSX1011_160322.dmg_.zip), rozbalte zip a spusťte instalátor dmg.
### Nastavení pracovního adresáře
Pokud Validátor nenachází Kakadu, je potřeba nastavit pracovní adresář obsahující soubor kdu_expand.exe (Windows), nebo kdu_expand (Linux, macOS). Např. C:\Program Files\kakadu pro Windows.

# Nástroje pro kontrolu e-publikací (PDF, EPUB)

## veraPDF
veraPDF kontroluje soubory PDF v e-publikacích (validace PDF/A). Minimální doporučená verze je veraPDF 1.24 (od ní je sjednocený formát XML výstupu). Ověřeno s veraPDF 1.30. Ke spuštění je potřeba Java 8, 11, 17 nebo 21.

Stránka projektu: https://verapdf.org/, instalátory: https://software.verapdf.org/releases/.
### Windows
Stáhněte instalátor https://software.verapdf.org/releases/verapdf-installer.zip, rozbalte ho a spusťte `java -jar verapdf-izpack-installer-*.jar` (název jar souboru závisí na verzi), případně dvojklikem. Pokračujte podle pokynů instalátoru. Instalační adresář obsahuje soubor `verapdf.bat`.
### macOS
Doporučená je instalace přes [Homebrew](https://brew.sh/):

```brew install verapdf```

Spustitelný soubor `verapdf` je pak v adresáři `$(brew --prefix)/bin` (typicky `/opt/homebrew/bin` na Apple Silicon, `/usr/local/bin` na Intelu). Alternativně lze použít instalátor stejně jako na Linuxu.

Poznámka: formule Homebrew má verzi 1.30.2, ale příkaz `verapdf --version` vypíše `veraPDF 1.30.0`. Je to verze aplikační části, knihovny mají verzi 1.30.2; jde o stejnou instalaci a Validátor s ní pracuje správně.
### Linux
Stáhněte a rozbalte https://software.verapdf.org/releases/verapdf-installer.zip a spusťte instalátor `java -jar verapdf-izpack-installer-*.jar` (v terminálu, případně s volbou `-console`). Zvolte instalační adresář, který obsahuje spustitelný soubor `verapdf`.
### Nastavení pracovního adresáře
Pokud Validátor nenachází veraPDF, je potřeba nastavit pracovní adresář obsahující spustitelný soubor `verapdf.bat` (Windows), nebo `verapdf` (Linux, macOS). Např. C:\Program Files\veraPDF pro Windows, `$(brew --prefix)/bin` pro macOS s Homebrew. V CLI se zadává parametrem `--verapdf-path`.
## EPUBCheck
EPUBCheck kontroluje soubory EPUB v e-publikacích. Minimální doporučená verze je EPUBCheck 5.0 (podpora EPUB 3.3). Ověřeno s verzí 5.4.0.

Pro spuštění EPUBCheck musí být v proměnné PATH program `java` (Java 8 nebo novější). Validátor EPUBCheck spouští příkazem `java -jar <adresář>/epubcheck.jar`, kde `java` je program z PATH, nikoli Java, ve které běží samotný Validátor. Pokud `java` v PATH chybí (typicky u GUI z instalátoru, které má vlastní přibalenou Javu), EPUBCheck se ohlásí jako nedostupný a je potřeba Javu doinstalovat a přidat do PATH.

Stránka projektu: https://github.com/w3c/epubcheck, ke stažení: https://github.com/w3c/epubcheck/releases.
### Windows
Z https://github.com/w3c/epubcheck/releases stáhněte soubor `epubcheck-<verze>.zip` a rozbalte ho do požadovaného adresáře (např. C:\Tools\epubcheck-5.4.0). Instalace spočívá jen v rozbalení. Výsledný adresář obsahuje `epubcheck.jar` a podadresář `lib`. Použijte cestu bez mezer, Validátor příkaz dělí podle mezer.
### macOS
Doporučená je instalace přes [Homebrew](https://brew.sh/):

```brew install epubcheck```

Adresář s `epubcheck.jar` je `$(brew --prefix epubcheck)/libexec`. Nezadávejte `$(brew --prefix)/bin`: je tam jen spouštěcí skript `epubcheck` bez `epubcheck.jar`. Alternativně lze použít zip archiv stejně jako na Linuxu.
### Linux
Z https://github.com/w3c/epubcheck/releases stáhněte `epubcheck-<verze>.zip` a rozbalte, např. `unzip epubcheck-5.4.0.zip -d ~/tools`. Výsledný adresář (např. `~/tools/epubcheck-5.4.0`) obsahuje `epubcheck.jar` a podadresář `lib`.
### Nastavení pracovního adresáře
Pokud Validátor nenachází EPUBCheck, je potřeba nastavit pracovní adresář obsahující soubor `epubcheck.jar` (rozbalený zip, ne adresář se skriptem `epubcheck`). Např. C:\Tools\epubcheck-5.4.0 pro Windows, `$(brew --prefix epubcheck)/libexec` pro macOS s Homebrew. V CLI se zadává parametrem `--epubcheck-path`.

# **Nástroje pro kontrolu zvukových souborů (WAV, mp3)**

## **MP3val**
http://mp3val.sourceforge.net/

Nástroj MP3val slouží k validaci formátu mp3 a k detekci možných poškození souborů mp3. Stažení nástroje: http://mp3val.sourceforge.net/ pro Windows stáhněte verzi _Download MP3val 0.1.8 binaries for Windows (frontend version 0.1.1 included) (130 Kb)_ (doplnit pro ostaní OS)
## **shntool**
http://shnutils.freeshell.org/shntool/

Nástroj shntool slouží ke kontrole předepsaných hodnot u zvukových souborů ve formátu WAV (dle https://www.ndk.cz/standardy-digitalizace/standardy-pro-zvukova-data) a zároveň slouží pro detekci poškození zvukového souboru WAV. Stažení nástroje: http://shnutils.freeshell.org/shntool/ pro Windows stáhněte verzi pro win32. 
## **Checkmate**
https://github.com/Sjord/checkmate

Nástroj Checkmate slouží pro kontrolu předepsaných hodnot u zvukových souborů ve formátu MP3 (dle https://www.ndk.cz/standardy-digitalizace/standardy-pro-zvukova-data).
Stažení nástroje:https://github.com/Sjord/checkmate/releases pro Windows stáhněte verzi _mpck-x.xx.ex_e, kde x.xx znamená číslo verze (např. mpck-0.21.exe) (doplnit pro jiné OS)
Ve verzi validátoru 2.1 je pro použití nástroje nutné smazat z názvu -0.21, validátor pracuje s příkazem mpck.exe.  