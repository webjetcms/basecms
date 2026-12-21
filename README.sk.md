# WebJET CMS

Základný projekt pre WebJET CMS s podporou nasadenia do externého Tomcatu 11.

## Spring Boot

V [build.gradle](build.gradle) stačí pre WebJET jedna závislosť. Starter načíta aj knižnice `admin`, `components` a `libs`.

```gradle
implementation "com.webjetcms:webjetcms-spring-boot-starter:${webjetVersion}"
```

Ak začínate s projektom zo Spring Initializr, pozrite si [návod pre nový projekt](https://docs.webjetcms.sk/latest/sk/install/spring-boot-starter). V `basecms` zostáva pôvodná spúšťacia trieda `SpringBootStarter`, konfigurácia databázy, HTTPS aj samostatná závislosť na `PD4ML` pre export PDF.

### Lokálne overenie vývojovej verzie

Kým starter nie je publikovaný, zostavte ho v susednom projekte `webjetcms`. V koreňovom priečinku `basecms` spustite nasledujúce príkazy.

```sh
(cd ../webjetcms && ant -f ant/build.xml starterRepository)
./gradlew verifyBootWar
```

Pri verzii `SNAPSHOT` vyhľadá Gradle lokálny starter rovnakej verzie v `../webjetcms/build/starter-repository`. Cestu môžete nastaviť aj cez `-PwebjetRepo=/cesta/k/repozitaru`. Prázdnym parametrom `-PwebjetRepo=` lokálny repozitár vypnete. Po zmene jadra alebo startera zopakujte zostavenie v `webjetcms`.

### Rozdelenie Gradle úloh

| Súbor | Účel |
| --- | --- |
| [repositories.gradle](gradle/repositories.gradle) | Repozitáre WebJETu, Maven Central a PD4ML |
| [war.gradle](gradle/war.gradle) | Balenie `war` a `bootWar`, knižnice Tomcatu a kontrola `verifyBootWar` |
| [public-war.gradle](gradle/public-war.gradle) | Verejná časť bez administrácie cez `buildAllArtifacts` |
| [dev.gradle](gradle/dev.gradle) | Lokálne spustenie, ladenie a vývojový certifikát |
| [quality.gradle](gradle/quality.gradle) | Testy, pokrytie kódu a kontrola závislostí |
| [e2e.gradle](gradle/e2e.gradle) | Inštalácia a spustenie testov CodeceptJS |
| [distribution.gradle](gradle/distribution.gradle) | Rozbalenie WAR, synchronizácia a aktualizačný ZIP |

## Gradle príkazy

Vždy používajte ```gradle wrapper``` použitím ```gradlew```, nikdy nepoužívajte priamo váš globálny ```gradle``` príkaz. Príkaz ```gradlew``` použije projektovú verziu gradle, nebude kolidovať verzia s vašou globálnou verziou.

Pridaním --info získate podrobnejšie informácie o behu príkazu

**kompilácia projektu**
```
gradlew compileJava
```

**kompilácia vrátane obnovenia knižníc (hlavne keď sa zmení SNAPSHOT verzia WJ)**

```
gradlew compileJava --refresh-dependencies --info
```

Vo vašom IDE môžu byť potrebné ďalšie kroky pre aktualizáciu knižníc tak, aby zmenu videlo aj IDE. Napr. vo VS Code je potrebné daný gradle príkaz vykonať z Gradle konzoly (v ľavej lište je ikona Gradle). Otvorte v ```Tasks``` uzol ```other```, kliknite pravým na ```compileJava``` a zvoľte možnosť ```Run Task With Args```. Ako argumenty použite ```--refresh-dependencies --info```. Prípadne si rovno cez možnosť ```Pin Task With Args``` príkaz aj s argumentami uložte do vlastného zoznamu.

**Zoznam závislostí/použitých jar knižníc**
```
gradlew dependencies --configuration default
```

**Vstavaný Tomcat**

Pre lokálny vývoj nastavte pripojenie v `src/main/resources/poolman-local.xml` alebo zadajte cestu cez premennú prostredia `webjetDbname`. Server zastavíte klávesmi `Ctrl+C`.

```sh
./gradlew bootRun
```

**Vytvorenie distribučného WAR archívu**
```
./gradlew war
```

Výstupom pre externý Tomcat je `build/libs/basecms-plain.war`. Úloha `./gradlew verifyBootWar` zostaví a skontroluje aj `basecms.war` s oddelenými knižnicami vstavaného Tomcatu.

ak máte WebJET v starom formáte (s rozbalenou štruktúrou kde vidno /admin súbory, všetky komponenty v /components/ aj všetky Java triedy vo /WEB-INF/classes/) môžete použiť:

```
gradlew updatezip
```

ktorý pripraví aktualizačný ZIP súbor v starom formáte. Vo WebJETe nastavte konf. premennú ```updateAllowFileUpload``` na ```true``` a následne môžete použiť vygenerovaný ZIP
balík pre aktualizáciu (cez Ovládací panel->Aktualizácia WebJETu->dole vybrať update.zip a uploadnúť).

## Aktualizácia WebJETu

Verziu WebJET CMS nastavte v bloku `ext` v súbore [build.gradle](build.gradle).

```gradle
ext {
    webjetVersion = '2026.0-boot-SNAPSHOT'
}
```

Prípona `SNAPSHOT` označuje vývojovú verziu, ktorá môže obsahovať rozpracované zmeny. Dostupné verzie nájdete v [dokumentácii](https://docs.webjetcms.sk/latest/sk/install/versions).
