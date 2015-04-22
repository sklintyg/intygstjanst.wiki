Intygstjänsten kan köras från Maven i en Jetty-container genom att gå till underkatalogen _/web_ och köra följande kommando:

    mvn jetty:run

Om inget annat anges så körs Intygstjänsten med profilen `dev`. För att köra Intygstjänsten med någon annan profil än dev så måste en override göras för spring.profiles.active på följande sätt:

    mvn jetty:run -Dspring.profiles.active=wc-all-stubs,wc-security-test

##Profilen dev
Profilen `dev` innebär följande:
* Intygstjänsten skapar upp en datakälla i form av en minnesbaserad H2 databas
* Datakällan populeras med testdata
* En webbkonsol som ger åtkomst till H2 databasen är aktiv
* Alla tjänstestubbar är aktiva
* SSL-konfiguration är inaktiv

##Andra profiler
Om Intygstjänsten körs via Maven med någon annan profil än `dev` sker följande:
* Intygstjänsten förväntar sig att det finns en datakälla tillgänglig via JNDI i containern
* Datakällans innehåll (tabeller etc.) verifieras mot Liquibase changelog
* Alla stubbar är inaktiva (om de inte aktiverats explicit, se [stubbar](Stubbar))
* SSL-konfiguration är aktiv

##Databasrelaterade profiler
Intygstjänsten innehåller två databasrelaterade profiler; `wc-init-db` och `wc-init-data`.

Om Intygstjänsten körs via Maven med profilen `wc-init-db` så kommer Liquibase att aktiveras och köras mot Intygstjänsten datakälla och skapa eller uppdatera tabeller i denna.

Profilen `wc-init-data` laddar Intygstjänsten datakälla med en uppsättning testdata.

T.ex för att initalisera en ren databas med tabeller och testdata kan Webcert köras på följande sätt:

     mvn jetty:run -Dspring.profiles.active=wc-init-db,wc-init-data
