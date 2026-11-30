# Äriprotsessi lihtsustatud kirjeldus

Käesolevas peatükis on püütud kirjeldada siseriiklike jäätmevedude ja jäätmearuandluse protsessi võimalikult väheses mahus, kuid piisavalt, et liidestuja mõistaks kasutatavaid termineid ja äriprotsessi määral, mis on vajalik PISTRIKu REST teenuste kasutuselevõtuks.

## Jäätmevedude jagunemine

Siseriiklikud jäätmeveod võib jaotada suures plaanis kaheks:
- vabaturu jäätmeveod
- korraldatud jäätmeveod

## Õigusaktid

Tulenevalt autoveo seaduse [§ 29 lg 3](https://www.riigiteataja.ee/akt/122122023007?leiaKehtiv#para29lg3) tuleb tasuliseks veoseveoks (sh jäätmete veoks) koostada veodokument (edaspidi saatekiri). Saatekirjale kantavad andmed on loetletud [§ 29 lg 4](https://www.riigiteataja.ee/akt/122122023007?leiaKehtiv#para29lg4) ja elektroonilise saatekirja kasutamise täiendavad nõuded [§ 29 lg 5](https://www.riigiteataja.ee/akt/122122023007?leiaKehtiv#para29lg5). Jäätmeveo saatekirja koostamise nõudeid on täpsustatud jäätmeseaduse [§ 117<sup>1</sup>](https://www.riigiteataja.ee/akt/107012026017#para117b1).

## Jäätmeveo saatekiri vs kaubaveo saatekiri

Siseriiklikud jäätmete veod sarnanevad tavapärasele nn kaubaveole sellepoolest, et jäätmed võetakse vedaja poolt pealelaadimiskohast transpordivahendile ja transporditakse mahalaadimiskohta ja antakse üle saajale.

Erisustena saab tulenevalt jäätmekäitlejatelt saadud sisendist välja tuua:
- **ühel jäätmeveo saatekirjal** võib olla **rohkem kui üks üleandja ja pealelaadimiskoht** (eriti näiteks korraldatud olmejäätmete vedu, kuid ka vabaturu jäätmete vedu, kui ühe veoringiga võetakse jäätmed peale mitmest kohast/üleandjalt)
- **vabaturu raames** teostatava jäätmeveo saatekirjale kantud andmed on **käsitletavad ärisaladusena**, mistõttu üks üleandja ei tohi näha teise üleandja andmeid ja niisamuti ei tohi vastuvõtja näha üleandja andmeid (va kui saatekirja koostaja on selleks eraldi loa andnud)
- ühel jäätmeveo ringil võidakse vedada **nii vabaturu- kui ka korraldatud olmejäätmete veoga** hõlmatud jäätmeid

## Jäätmeveo osapooled ja ligipääsuõigused

Igas jäätmeveos osalevad alati vähemalt järgmised osapooled:

- **Üleandja ehk saatja** – isik, kes annab jäätmed vedajale veoks üle. Enamasti on selleks jäätmete tekitaja.
- **Vedaja** – isik, kes veab jäätmed pealelaadimiskohast mahalaadimiskohta
- **Vastuvõtja ehk saaja** – isik, kes võtab jäätmed vastu mahalaadimiskohas

Lisaks eelpool nimetatud kolmele osapoolele täidab üks neist **saatekirja koostaja** rolli või on selleks üks alljärgmistest osapooltest kes võivad esineda jäätmete veol:

- **Alltöövõtjast vedaja** – isik, kes teostab jäätmete vedu saatekirjale kantud vedaja korraldusel
- **Tellija (sh muu isik)** – isik, kes läbi saatekirjale kantud üleandja omab lugemisõigustes ligipääsu saatekirjale kantud andmetele analoogselt saatekirjale kantud üleandjale

Seega kokku on 6 erinevat rolli, kusjuures vaid saatekirja koostaja omab õigust saatekirjal muudatusi teha. Siiski vastuvõtja saab saatekirjale lisada vastuvõetud jäätmete kaaluraporti ka siis kui ta ise pole saatekirja koostaja, va juhul kui koostaja on kaaluraporti andmete muutmise lukustanud (BR-WN-045).

Kuna saatekiri sisaldab ärisaladusena käsitletavaid andmeid siis saatekirjale kantud jäätmeveo osapooled omavad ligipääsu vaid enda kohta käivatele andmetele ja sellise jäätmeveo osapoole andmetele, kellega ta jäätmeveos otseselt kokku puutub (nt üleandja näeb enda ja vedaja andmeid, kuid ei näe vastuvõtja ja teiste üleandjate andmeid ning vastuvõtja näeb vedaja ja enda andmeid). Välja arvatud, kui koostaja on saatekirjal üleandja/vastuvõtja jäätmeveo osapoole andmetes eraldi märkinud andmed nähtavaks. Saatekirja koostaja pääseb ligi kõigile enda poolt koostatud saatekirja andmetele.

### Ligipääs X-tee API kaudu

PISTRIKusse sissestatud andmetele pääseb x-tee API kaudu ligi see juriidiline isik, kelle poolt saadetud x-tee päringud täidavad mõlemad allolevad tingimused:

1. Juriidiline isik saab x-teel päringuid teostada ja tema (või platvormiteenuse pakkuja) x-tee alamsüsteemile on PISTRIKu poolt pakutavad teenused KAUR-i turvaserveris avatud ning
2. PISTRIKu iseteeninduskeskkonnas on genereeritud API võti mis on kehtiv ja mis lisatakse iga päringu päisesse

Seega x-tee andmevahetuses tugineb ligipääsuõiguste kontroll neljal elemendil:
- X-tee liikmesus
- Ligipääsu kontroll kliendi alamsüsteemile tarbija turvaserveris
- Ligipääsu kontroll teenusepakkuja alamsüsteemis (st kas teenused on avatud tarbivale alamsüsteemile)
- PISTRIKu API-s API võtme kontroll

### Ligipääs PISTRIKu iseteeninduskeskkonnas

PISTRIKu iseteeninduskeskkonna kaudu pääsevad endaga seotud andmete ligi vaid Eesti eID vahendiga autenditud kasutajad või eIDAS taristu kaudu EL-i liikmesriigis väljastatud kõrge turvalisuse tasemega eID vahendiga autenditud välismaalased. Autenditud kasutaja poolt sisselogimisel rollivaliku vaates valitud juriidiline isik (äriregistrikood) või füüsiline isik (isikukood) peab olema kantud saatekirjale jäätmeveo osapoolena või jäätmearuande käitlustoiming peab olema seotud tema jäätmekäitluskohaga.

## Jäätmeveo osapoolte liigid

Andmete kvaliteedi tagamiseks ja PISTRIKus saatekirja vormil väljade juhtimis- ja kontrolliloogika toimimiseks on saatekirjal jäätmeveo osapooled jaotatud omakorda erinevateks liikideks sõltuvalt osapoole andmete algallikast:

- **Juriidiline isik (JURIDICAL_PERSON)** – Eesti äriregistris registreeritud eraõiguslik juriidiline isik (nt OÜ, AS, MTÜ, SA, korteriühistud, FIE-d jt) ja avalik-õiguslik juriidiline isik (riigi- ja kohaliku omavalitsuse asutused). Vaikevalik PISTRIKus saatekirja koostamisel. Saatekirjale saab juriidilise isiku andmed kanda vaid läbi äriregistri, st valitav isik peab olema eelnevalt äriregistris registreeritud. Äriregistris on juriidiliste isikute registrikood kaheksakohaline positiivne täisarv (nt 12345678)
- **Välismaa juriidiline isik (JURIDICAL_FOREIGN_PERSON)** – juriidiline isik, kes pole Eesti äriregistris registreeritud (nt välismaised ettevõtted, kes teostavad ajutiselt mingit tööd Eestis või Eestis püsivalt tegutsevad välismaised organisatsioonid, saatkonnad ja esindused)
- **Füüsiline isik (PHYSICAL_PERSON)** – Eesti rahvastikuregistrisse kantud Eesti eID-d omav füüsiline isik (nn eraisik). Saatekirja jäätmeveo osapoole isikukoodi lahtrisse sisestatav isikukood peab vastama Eesti isikukoodide mustrile ([Isikukoodide moodustamise ja andmise kord](https://www.riigiteataja.ee/akt/119112025003))
- **Välismaa füüsiline isik (PHYSICAL_FOREIGN_PERSON)** – füüsiline isik, kes ei oma Eesti eID-d (nt EL-i kodanik, kes soovib PISTRIKusse sisse logida riikliku autentimisteenuse GovSSO vahendusel eIDAS taristu kaudu oma liikmesriigi eID vahendiga)
- **Laev (SHIP)** – Eesti elektroonilises mereinfosüsteemis (EMDE) koostatud jäätmete eelteatiselt (sadamaseadus § 27) PISTRIKusse päritavad laevade andmed või PISTRIKu siseselt hallatavate laevade (nt reidile jäävad laevad) andmed

Laev saab saatekirjal esineda vaid üleandjana ja vedajana. Ülejäänud liigid saavad esineda kõigis teistes jäätmeveo osapoolte rollides.

![Jäätmeveo osapoolte liikide loogiline andmemudel](images/waste-note-party-type-logical-data-model.png)

## Jäätmevedude liigitusmustrid

**Vabaturu jäätmevedu:**
- Ettevõttesisene jäätmevedu
- Juriidilisest isikust üleandja, kes pole jäätmearuande kohuslane
- Juriidilisest isikust üleandja, kelle pealelaadimiskoht on jäätmearuandekohuslane
- Füüsilisest isikust üleandja
- Füüsilisest isikust üleandja, kelle pealelaadimiskoht on jäätmearuandekohuslane
- Füüsilisest isikust vastuvõtja, kes on jäätmearuandkohuslane
- Füüsiline isik toob ise enda poolt tekitatud jäätmed jäätmekäitlejale
- Jäätmejaamas eraisikutelt vastu võetud jäätmete koondsaatekiri
- Juriidilisest isikust välismaine üleandja
- Laevadel tekkinud jäätmete vedu otse laevalt
- Laevadel tekkinud jäätmete vedu sadama territooriumil vaheladustuskohast

**KOJV jäätmevedu:**
- KOJV eraisikust üleandja ehk kodumajapidamisest pealevõtt
- KOJV juriidilisest isikust üleandja
- KOJV juriidilisest isikust jäätmearuandekohuslasest üleandja

## Saatekirja number ehk unikaalne identifikaator (UUIDv7)

Igal siseriiklikul jäätmeveo saatekirjal peab olema **unikaalne idetifikaator** ehk **saatekirja number**, mis võimaldab tagada:

- **Jäätmeveo osapoolte vahelist koordineerimist** – jäätmete üleandja, vedaja ja vastuvõtja viitavad kõik samale dokumendile sama numbriga, seeläbi vältides võimaliku segadust ja halduskoormust suhtluses
- **Jälgitavust ja kontrolli ning toimib tõendusmaterjalina** - iga veokord saab selge identifikaatori, mis seob konkreetse veo kindlate osapoolte, koguste ja jäätmeliikidega
- **Dubleerimise ja pettuste vältimist** - unikaalne number takistab ühe ja sama saatekirja mitmekordset kasutamist erinevate vedude jaoks

### Reeglid ja nõuded
Saatekirja unikaalset identifikaatorit peab saama määrata saatekirja esmakordsel loomisel alliksüsteemis, st kui saatekiri luuakse algselt jäätmekäitleja süsteemis siis genereerib selle jäätmekäitleja süsteem, kui aga saatekiri luuakse algselt PISTRIKus siis genereeritakse identifikaator PISTRIKu poolt.

Saatekirja identifikaator peab tagama ühe ja sama saatekirja üheselt identifitseerimise kõigis infosüsteemides. Näiteks võib saatekiri olla algselt loodud jäätmevedaja infosüsteemis, kust edastatakse andmed PISTRIKusse, millest omakorda pärib andmeid jäätmete vastuvõtja infosüsteem. Niisamuti võidakse saatekiri hoopis luua algselt PISTRIKus, kust neid andmeid pärib masinliidese vahendusel mõni saatekirjale kantud jäätmeveo osapool. Kõigis neis infosüsteemides peab saatekirja identifikaator olema sama.

PISTRIK ei tohi muutuda globaalse unikaalsuse tagamise keskseks koordinaatoriks ehk süsteemiks milles saatekirjale määratakse identifikaator, et vältida olukordi, kus jäätmekäitlejate infosüsteemid ei saa saatekirju luua, kuna PISTRIKu masinliideses on tõrkeid vmt põhjustel.

### Saatekirja identifikaatori tehnilise lahenduse valiku kaalutlus
Ärireeglitest ja -vajadustest tulenevalt peab saatekirja identifikaator olema nn globaalselt unikaalne ning genereeritav ka väljaspool PISTRIKu infosüsteemi.

Kalendriaastas koostatakse Eestis siseriiklikke jäätmeveo saatekirju üle 100 000, seega peab saatekirja identifikaatori tehniline lahendus võimaldama andmete kiiret pärimist andmebaasides ehk olema hästi indektseeritav.

Tehniline lahendus peab olema standardiseeritud ning kasutatav enamlevinud tehnoloogilistel platvormidel.

> Eelnevaid vajadusi ja piiranguid arvesse võttes jõuti seisukohale, et saatekirja unikaalne identifikator peab põhinema: UUIDv7 ([RFC-9562](https://www.rfc-editor.org/rfc/rfc9562.html#uuidv7)).

#### Lisainfot UUIDv7 kohta

- UUIDv7 ülevaade: https://uuidv7.org/
- RFC-9562: https://www.rfc-editor.org/rfc/rfc9562.html#uuidv7

### UUIDv7 puudus
UUIDv7 peamiseks puuduseks on arvestatav keerukus täispika saatekirja väärtuse edastamine inimeste vahelises suhtluses. Kuid selle lahenduseks on näiteks PISTRIKu kasutajaliideses võetud kasutusele saatekirja nn lühiID ehk täispika UUIDv7 lõpuosa, mis peaks tagama piisava unikaalsuse ja kasutusmugavuse (tippimise peale sobivate vastete jooksev väljafiltreerimine). Näiteks saatekirja identifikaatori `019c7a06-4e53-775b-a3fa-0130ff9ca437` lühi-ID-ks on `0130ff9ca437`.