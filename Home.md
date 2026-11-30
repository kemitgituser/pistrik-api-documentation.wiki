# PISTRIKu API liidestumisjuhend

## API ülevaade

Eesti jäätmeinfosüsteem (edaspidi PISTRIK) koondab endas Eesti **siseriiklike jäätmeveo saatekirju** ja jäätmekäitluskohtades teostatavate **taaskasutamis- ja kõrvaldamistoimingute** andmeid. PISTRIKus saavad jäätmeveo osapooled vaadata ja koostada siseriiklike jäätmeveo saatekirju ning jäätmekäitlejad näidata jäätmekäitlustegevuste andmeid (kõnekeeles tuntud ka kui platsitoimingud) jäätmearuandes.

PISTRIKu API (edaspidi API) on **x-teel** tarbitav [RESTful API](https://en.wikipedia.org/wiki/REST), mis võimaldab masinliidese kaudu vahetada andmeid jäätmeinfosüsteemiga PISTRIK. Andmete vahetamise (nii päringud kui vastused) vorminguna on kasutusel JSON ([RFC 8259](https://datatracker.ietf.org/doc/html/rfc8259)). Andmevahetus x-tee liikmete vahel toimub x-tee REST sõnumiprotokolliga ([Message Protocol for REST](https://docs.x-tee.ee/Protocols/pr-rest_x-road_message_protocol_for_rest.html)). PISTRIKu REST API on TEST x-teel publitseeritud alamsüsteemi `ee-test/GOV/70009540/kotkas-pistrik` all `xroadservice` nimena.

API pakub PISTRIKu veebipõhises iseteeninduskeskkonnas (https://pistrikkoolitus.envir.ee) autenditud ja autoriseeritud kasutajale pakutava funktsionaalsusele analoogset võimalust PISTRIKusse sisestatavate andmetega lisamise, vaatamise, muutmise ja kustutamise (nn [CRUD](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete)) toimingute teostamiseks masinliidese kaudu, näiteks:

- Jäätmeveo osapoolel lisada, vaadata, muuta ja kustutada **siseriiklike ohtlike- ja tavajäätmete veo saatekirju**
- Jäätmearuandekohuslasel lisada, vaadata, muuta ja kustutada **jäätmekäitluskohas teostatud jäätmekäitlustoimingute** andmeid
- Jäätmearuandekohuslastel pärida **jäätmealastelt keskkonnalubadelt** andmeid millistes jäätmekäitluskohtades milliseid jäätmeid on lubatud vastu võtta ja millistes kogustes ladustada ja käidelda ning millist taaskasutamis- ja kõrvaldamistoimingut teostada

Tulenevalt avaliku teabe seaduse [§ 43<sup>9</sup> lg 5](https://www.riigiteataja.ee/akt/105072025003?leiaKehtiv#para43b9lg5) on PISTRIKu API tarbitav vaid infosüsteemide andmevahetuskihi ehk [x-tee](https://www.ria.ee/riigi-infosusteem/andmevahetuse-platvormid/andmevahetuskiht-x-tee) kaudu:

> (5) Andmevahetus riigi infosüsteemi kuuluvate andmekogudega ja riigi infosüsteemi kuuluvate andmekogude vahel toimub läbi riigi infosüsteemi andmevahetuskihi.

# Eeltingimused

API tarbijaks saavad hetkel olla vaid era- ja avalikõiguslikud juriidilised isikud, kes on liitunud Eesti x-tee andmevahetuskihiga.

> [!IMPORTANT]
> PISTRIKu API-ga liidestumist tuleb alustada TEST x-teel alamsüsteemi **ee-test/GOV/70009540/kotkas-pistrik** all publitseeritud teenuste kaudu, kuna antud alamsüsteemi teenused on suunatud vastu **pistrikkoolitus.envir.ee** keskkonda, millele on liidestujatel ligipääs (st PISTRIKu kasutajaliideses on võimalik API võtit genereerida ja kontrollida andmevahetuse toimimises). DEV x-teel alamsüsteemi **ee-dev**/GOV/70009540/kotkas-pistrik all publitseeritud teenused on ette nähtud PISTRIKu enda arendustööde jaoks ja neile liidestujatele ligipääsu ei võimaldata, kuna kasutajaliides pole välisvõrgust kättesaadav.

API kasutamiseks nn **otsetarbijana** (x-tee päringute algataja on x-teel tarbiva alamsüsteemi omanik) on tarvis:

- X-tee [liikmelisus](https://abi.ria.ee/xtee/x-tee-kasutusele-votmiseks) ja x-tee turvaserver (osta [teenusena](https://abi.ria.ee/xtee/majutatud-turvaserver) või [paigaldada ise](https://abi.ria.ee/xtee/turvaserveri-kasutusele-votmine))
- Keskkonnaagentuuri x-tee turvaserveris peavad PISTRIKu poolt [pakutavad x-tee teenused](https://www.x-tee.ee/et/service-catalog/xroadservice/services/532726525/70009540/kotkas-pistrik/EE-TEST/-) (`ee-test/70009540/kotkas-pistrik/xroadservice`) olema tarbimiseks avatud (ligipääsuõigust saab kontrollida X-tee metadata listMethods päring). Teenuse avamist saab taotleda x-tee.ee iseteeninduskeskkonna kaudu.
- API võti – genereeritav PISTRIKu iseteeninduskeskkonnas

PISTRIKu APIga andmevahetuseks nn **platvormiteenuse pakkuja vahendusel** (x-teel PISTRIKuga andmevahetus toimub platvormiteenuse pakkuja alamsüsteemi kaudu) on tarvis:

Platvormiteenuse pakkujalt:
- X-tee [liikmelisus](https://abi.ria.ee/xtee/x-tee-kasutusele-votmiseks) ja x-tee turvaserver (osta [teenusena](https://abi.ria.ee/xtee/majutatud-turvaserver) või [paigaldada ise](https://abi.ria.ee/xtee/turvaserveri-kasutusele-votmine))
- Keskkonnaagentuuri x-tee turvaserveris peavad PISTRIKu poolt pakutavad x-tee teenused[](https://www.x-tee.ee/et/service-catalog/xroadservice/services/532726525/70009540/kotkas-pistrik/EE-TEST/-) olema tarbimiseks avatud platvormiteenuse pakkuja alamsüsteemile
- Platvormiteenuse pakkuja on liidestanud oma infosüsteemi PISTRIKu x-tee API-ga
- API võti - platvormiteenuse pakkuja klient on PISTRIKu iseteeninduskeskkonnas genereerinud platvormiteenuse pakkuja ja endaga seotud API võtme

Liidestuja tunneb [x-tee REST sõnumiprotokolli](https://github.com/nordic-institute/X-Road/blob/develop/doc/Protocols/pr-rest_x-road_message_protocol_for_rest.md) ja RESTful API põhimõtteid.

# Liidestumismustrid

PISTRIKuga liidestumiseks on mitmeid erinevaid viise:

1. Veebipõhise **iseteeninduskeskkonna kasutamine** – PISTRIKusse sisseloginud kasutaja haldab andmeid PISTRIKus käsitsi ehk tegemist on nn inimliidesega (alloleval joonisel kajastatud siniste joontega)
2. Ettevõttesisese infosüsteemi **otseliidestamine PISTRIKuga** – ettevõttesisene infosüsteem liidestatakse otse x-tee vahendusel PISTRIKu API-ga (st PISTRIKu x-tee teenuseid tarbitakse otse liidestuva ettevõtte x-tee alamsüsteemist) (alloleval joonisel kajastatud roheliste joontega)
3. Liidestumine **platvormiteenuse pakkuja infosüsteemi vahendusel** – platvormiteenuse pakkuja infosüsteemi sisestatud andmed edastab platvormiteenuse pakkuja x-tee kaudu PISTRIKusse (st PISTRIKu x-tee teenuseid tarbitakse platvormiteenuse pakkuja x-tee alamsüsteemist) (alloleval joonisel kajastatud pruunide joontega)

Samaaegselt võivad ühel ettevõttel olla kasutusel ka rohkem kui üks liidestumisviis, näiteks kui ettevõttel jäätmekäitlustoiminguid teostatakse vähe siis need sisestatakse käsitsi PISTRIKu iseteeninduskeskkonda. Kui ettevõte teeb ka nt KOJV vedu ja selleks on loodud ettevõttesisene infosüsteem, milles saatekirjad algselt koostatakse siis saatekirjade andmete edastamiseks PISTRIKusse liidestatakse ettevõttesisene süsteem otseliidestusega PISTRIKuga. Samas võib esineda ka juhtumeid, kus lisaks eelpool toodule mingi kindel saatekirjade voog kajastatakse platvormiteenuse infosüsteemis siis selles andmete edastamine PISTRIKusse toimub läbi platvormiteenuse liidestuse. Seega PISTRIK iseeenesest toetab ühe ettevõtte kohta samaaegselt kõiki kolme liidestusviisi, lihtsalt igas liidestuses kasutatakse erinevat API autentimisvõtit.

Alloleval PISTRIKuga liidestumise kontekstidiagrammil on kajastatud kolm erinevat liidestumisviisi ja ühtlasi on välja toodud ka ülejäänud olulise tähtsusega infosüsteemid nagu äriregister, aadressiandmete süsteem (ADS), elektrooniline mereinfosüsteem (EMDE) ja Keskkonnaotsuste infosüsteem (KOTKAS).
![PISTRIKu liidestumismustrite konteksti diagramm](images/pistrik-context.png)

Joonisel on komponentide vahelistes loogilistes sõltuvustes kajastatud kuuli ja pesaga tähistust (_ball-and-socket notation_) tuntud ka kui nn pulgakommi notatsioon. Sõltuvust tuleks tõlgendada selliselt, et komponent, mille poolt on pulgakomm välja suunatud pakub (pulgakommi) teisele poolele ehk tarbijale (poolring/pesa/kauss) teenust/andmeid. Näiteks äriregister ja ADS pakuvad PISTRIKule ning ettevõtete infosüsteemidele vajalikke juriidiliste isikute ning aadressiandmeid. PISTRIK omakorda pakub turvaserveri kaudu tarbitavaid REST API teenuseid ja lisaks ka veebibrauseris tarbitavat iseteeninduskeskkonda.
PISTRIKu API-ga liidestumiseks saatekirjade andmete edastamiseks PISTRIKusse tuleb liidestuvas infosüsteemis võtta reeglina kasutusele äriregistri ja aadressiandmete andmed, et ühed ja samad andmed oleksid kasutusel nii liidestuvas infosüsteemis kui ka PISTRIKus.

PISTRIK on x-tee kaudu omakorda liidestatud:
- **Äriregistrist** päritakse saatekirjadele kantavate juriidilisest isikust jäätmeveo osapoolte andmed (äriregistri kood, nimi, postiaadress) ja esindusõigused
- **Aadressiandmete süsteemi (ADS)** In-ADS-i komponendist päritakse PISTRIKus saatekirja koostamisel tippimise peale pakutavaid peale- ja mahalaadimiskohtade aadressiandmeid ning x-tee kaudu hoitakse ADS-ist ajakohasena PISTRIKusse salvestatud aadressiandmeid
- **Elektroonilisest mereinfosüsteemist (EMDE)** päritakse regulaarselt ja hoitakse ajakohasena Eesti sadamatesse saabuvate laevade andmeid
- **Keskkonnaotsuste infosüsteemist (KOTKAS)** päritakse jäätmealaste keskkonnalubade ja jäätmekäitluskohtade andmeid

PISTRIKu API-ga liidestumiseks saatekirjade andmete edastamiseks PISTRIKusse tuleb liidestuvas infosüsteemis võtta reeglina kasutusele äriregistri ja aadressiandmete andmed, et ühed ja samad andmed oleksid kasutusel nii liidestuvas infosüsteemis kui ka PISTRIKus.
