Dette er bare et klientbibliotek, men det kan være fint å kjenne den vanlige flyten med litt tips og triks

## 1. Utvikling
- Trenger ikke mer begrunnelse. Do your thang.

## 2. Testing
Testing er testing, men her er noen tips:
* Det er to testprofiler i prosjektet - `smokeTests` og `unitTests`. Disse kan kjøres slik som f. eks. dette:
```
mvn clean install -PsmokeTests
```
* Alle commits som pushes vil kjøres på [Travis](https://travis-ci.org/difi/sikker-digital-post-klient-java/builds/) med `unitTests`-profilen. 

## 3. Versjonering
Prosjektet har fulgt [SemVer](http://semver.org) strengt fra og med versjon [2.0.0](https://github.com/difi/sikker-digital-post-klient-java/releases/tag/2.0.0). For å sjekke om du har endret API-et så kan du kjøre 
```
mvn japicmp:cmp
```
, som vil gi deg en finfin oppsummering i html. 


## 4. Release
Gjøres med [_Maven release plugin_](http://maven.apache.org/maven-release/maven-release-plugin/)
```
mvn release:prepare
mvn release:perform
```