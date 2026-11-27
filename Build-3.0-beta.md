> **Verze 3.0-beta.** Tato stránka popisuje předběžné vydání 3.0-beta a může se ještě měnit. Pro aktuální verzi 2.9 platí [původní stránka](https://github.com/NLCR/komplexni-validator/wiki/Build).

Tato stránka popisuje sestavení Komplexního validátoru 3.0 ze zdrojových kódů. Hotové aplikace ke stažení jsou na stránce [vydání](https://github.com/NLCR/komplexni-validator/releases), instalace je popsaná na stránce [Instalace](https://github.com/NLCR/komplexni-validator/wiki/Instalace-3.0-beta).

# Požadavky #
 * **JDK 17 nebo novější** (stačí například jen JDK 21). Kód se vždy překládá pro Javu 17, výsledné jary tedy běží na Javě 17 a novější. Gradle toolchain se nepoužívá, sestavení běží s JDK, které je v `JAVA_HOME` nebo v PATH.
 * Git a při prvním sestavení přístup k internetu (Gradle stáhne závislosti). Gradle samotný instalovat nemusíte, repozitář obsahuje Gradle wrapper (`gradlew`, ve Windows `gradlew.bat`).

Verzi Javy ověříte příkazem:
```
java -version
```

Zdrojové kódy jsou v repozitáři [NLCR/komplexni-validator](https://github.com/NLCR/komplexni-validator). Všechny příkazy `./gradlew …` spouštějte z kořenového adresáře repozitáře (ve Windows `gradlew.bat …`).

# Sestavení a testy #
```
./gradlew clean build
```
Přeloží všechny moduly a spustí jejich testy. Každý modul po testech vypíše jeden řádek s počtem testů a výsledkem. Testy běží bez sítě: Resolver URN:NBN se v nich nevolá. Před vydáním musí všechny testy projít.

Moduly repozitáře:

| modul | obsah |
|---|---|
| `modules/sharedModule` | jádro: engine pravidel, detekce DMF, konfigurace validátoru (`validatorConfig`), většina testů |
| `modules/cliModule` | příkazová řádka |
| `modules/guiModule` | desktopová aplikace (JavaFX) |

## Kde vzniknou jary ##
Výsledek je v adresáři `build/libs/` příslušného modulu, verze je hodnota `appVersion` (viz [Verze](#verze)):

| soubor | obsah |
|---|---|
| `modules/cliModule/build/libs/cliModule-<verze>.jar` | CLI se všemi závislostmi, spustitelný příkazem `java -jar` |
| `modules/guiModule/build/libs/guiModule-<verze>-shadow.jar` | GUI se závislostmi (podklad pro balíčky z jpackage); vzniká úlohou `./gradlew :modules:guiModule:shadowJar` |
| `modules/sharedModule/build/libs/sharedModule-<verze>.jar` | jádro (s knihovnami, na kterých závisí), samostatně se nepoužívá |

Jen CLI jar bez spuštění testů:
```
./gradlew :modules:cliModule:jar
```
CLI čte konfiguraci validace vždy z adresáře zadaného parametrem `--config-dir`, při spuštění z repozitáře tedy například:
```
java -jar modules/cliModule/build/libs/cliModule-<verze>.jar \
    --action VALIDATE_PSP --psp /cesta/k/baliku \
    --config-dir modules/sharedModule/src/main/resources/nkp/pspValidator/shared/validatorConfig
```
Vydaný zip `KomplexniValidatorCLI-<verze>.zip` obsahuje jar pod názvem `KomplexniValidatorCLI.jar` a adresář `validatorConfig`, sestavuje se podle [release.md](https://github.com/NLCR/komplexni-validator/blob/master/release.md). Použití CLI je popsané na stránce [Validace](https://github.com/NLCR/komplexni-validator/wiki/Validace-3.0-beta).

## Spuštění přímo z Gradle ##
```
./gradlew :modules:guiModule:run
```
spustí grafickou aplikaci. CLI mají úlohy například:
```
./gradlew :modules:cliModule:runHelp
./gradlew :modules:cliModule:runVersion
./gradlew :modules:cliModule:runDevValidateFundUnit
```
Poslední z nich validuje syntetický balíček jednotky fondu z testovacích dat s vypnutými nástroji pro obraz a zvuk. Všechny úlohy jsou definované v [modules/cliModule/build.gradle](https://github.com/NLCR/komplexni-validator/blob/master/modules/cliModule/build.gradle), úlohy GUI v [modules/guiModule/build.gradle](https://github.com/NLCR/komplexni-validator/blob/master/modules/guiModule/build.gradle). Úlohy s předponou `runDevMr` jsou nastavené pro konkrétní vývojový počítač a jinde nepoběží.

# Soubory vydání #
Instalátory, portable aplikace a zipy, které se nahrávají do vydání na GitHubu (`KomplexniValidatorCLI-<verze>.zip`, `KomplexniValidatorGUI-<verze>.zip`, portable verze pro Windows a Linux, instalátory `.exe` pro Windows a `.dmg` pro macOS), se sestavují podle postupu v [release.md](https://github.com/NLCR/komplexni-validator/blob/master/release.md). Je tam popsaná příprava verze, sestavení pomocí `jpackage` (na Windows s WiX Toolset 3.14), skript `tools/release/build-assets.sh` a vydání na GitHubu. Postup se tu neopakuje, aby se neudržoval na dvou místech. V `build.gradle` se před sestavením nic ručně nemění.

# Verze #
Verze aplikace je zapsaná na jediném místě, v souboru `gradle.properties` jako `appVersion`. Z ní Gradle při sestavení vyrobí číslo verze a datum sestavení, které vypisuje CLI (`--version`), GUI i protokoly, a názvy jarů. Povolený tvar je `MAJOR.MINOR[.PATCH]` s volitelnou příponou předvydání:

| tvar | příklad |
|---|---|
| předvydání alpha, beta, rc | `3.0-alpha`, `3.0-alpha2`, `3.0-beta`, `3.0-beta2`, `3.0-rc1` |
| vydání | `3.0`, `3.0.1` |
| rozpracovaný stav mezi vydáními | `3.1-dev` |

První předvydání daného stupně je bez čísla (`3.0-alpha`), další se číslují od 2 (`3.0-alpha2`). Přípona `-dev` označuje rozpracovaný stav a nikdy se netaguje. Tag vydání je vždy `v<appVersion>` (`v3.0-alpha`, `v3.0`). Jiný tvar verze Gradle odmítne s chybou.

Číselná verze instalátoru se z `appVersion` odvodí sama. Ve Windows roste i mezi předvydáními téže verze (například `3.0-alpha` je 3.0.101 a `3.0` je 3.0.900), takže novější sestavení starší při instalaci nahradí. Pravidla převodu jsou v [gradle/app-version.gradle](https://github.com/NLCR/komplexni-validator/blob/master/gradle/app-version.gradle) a v [release.md](https://github.com/NLCR/komplexni-validator/blob/master/release.md).

Verzi konfigurace validátoru (`validatorConfig`) nese soubor `manifest.properties` v jejím kořeni (`configVersion`, hlavní a vedlejší číslo verze aplikace, se kterou konfigurace vyšla). Aplikace 3.x načte jen konfiguraci 3.x; při jiné vedlejší verzi upozorní a pokračuje. Při změně hlavní nebo vedlejší verze aplikace se `configVersion` upravuje, hlídá to test.
