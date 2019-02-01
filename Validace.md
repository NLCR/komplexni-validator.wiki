# Aplikace pro terminál/příkazový řádek (CLI) #

Pro spuštění CLI verze aplikace je potřeba Java a to minimálně ve verzi 8. 

## Validace PSP balíku (adresář) ##
```
java -jar KomplexniValidatorCLI-verze.jar 
             --action VALIDATE_PSP
             --config-dir /cesta/k/adresari/validatorConfig 
             --psp /cesta/k/adresari/psp/baliku
             --action VALIDATE_PSP
```
## Validace PSP balíku (ZIP soubor) ##
```
java -jar KomplexniValidatorCLI-verze.jar 
             --action VALIDATE_PSP
             --config-dir /cesta/k/adresari/validatorConfig 
             --psp /cesta/k/zip/souborupsp/baliku
             --tmp-dir /cesta/k/adresari/s/docasnymi/soubory
             --action VALIDATE_PSP
```
## Validace skupiny PSP balíků (adresář) ##
```
java -jar KomplexniValidatorCLI-verze.jar 
             --action VALIDATE_PSP_GROUP
             --config-dir /cesta/k/adresari/validatorConfig 
             --psp-group /cesta/k/adresari/obsahujicim/psp/baliky
             --action VALIDATE_PSP_GROUP
```
## Validace skupiny PSP balíků (ZIP soubor) ##
```
java -jar KomplexniValidatorCLI-verze.jar 
             --action VALIDATE_PSP_GROUP
             --config-dir /cesta/k/adresari/validatorConfig 
             --psp-group /cesta/k/zip/souboruobsahujicim/psp/baliky
             --tmp-dir /cesta/k/adresari/s/docasnymi/soubory
             --action VALIDATE_PSP_GROUP
```

Případně s dalšími nepovinnými parametry. Přesný seznam parametrů lze zjistit následovně:
```
java -jar KomplexniValidatorCLI-verze.jar --help
```

# Poznámky #
 * Není doporučeno používat mezery a diakritiku v adresářové cestě k PSP balíkům. Některé verze externích nástrojů pro validaci obrazových dat nezvládnou takové cesty zpracovat. Více v [#30](https://github.com/NLCR/komplexni-validator/issues/30).




