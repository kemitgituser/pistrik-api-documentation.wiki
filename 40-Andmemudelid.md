# Kontseptuaalsed mudelid

## Siseriikliku jäätmeveo saatekirja kontseptuaalne mudel

Siseriikliku jäätmeveo saatekirja kontseptuaalse mudeli eesmärk on anda ülevaade jäätmeveo saatekirja peamistest loogilistest osadest ja nendevahelistest seostest.
![Siseriikliku jäätmeveo saatekirja kontseptuaalne mudel](images/conceptual-waste-note-model.png)

Ühel saatekirjal on jäätmeveo osapooltena kantud vaid üks vastuvõtja ehk saaja ja üks vedaja ning üks kuni mitu saatjat ehk üleandjat.

Juhul kui jäätmete vedaja delegeerib veo teisele vedajale ehk alltöövõtjast vedajale siis kantakse saatekirjale ka alltöövõtjast vedaja andmed. Alltöövõtjast vedajaid saab saatekirjal olla vaid üks. Juhul kui jäätmete veo tellib muu isik kui saatja/vedaja/vastuvõtja siis kantakse iga üleandjaga seotult saatekirjale veo tellija. Juhul kui saatekirjale kantud üleandjaga seotud andmetele on tarvis ligipääsu anda muule isikule (nt hanke võitjale/emaettevõttele vmt) siis kantakse saatekirjale üleandjaga seotud muu isik analoogselt tellijale. Tellijat/muud isikut saab saatekirja igas üleandja sektsioonis olla kuni 5.

Saatekirjal saab olla vaid üks vastuvõtjaga seotud mahalaadimiskoht/-aadress ja üks kuni mitu pealelaadimiskohta/-aadressi iga üleandjaga seotult.

Iga üleandjaga seotult tuleb saatekirjale kanda üks jäätmete pealelaadimiskoht või pealelaadimiskoha aadress, kusjuures juhul kui jäätmed võetakse peale jäätmearuandekohuslase jäätmekäitluskohast (JKK koodiga objekt) siis peab pealelaadimiskohana valima eelpool nimetatud objekti, et saatekirja üleandjapoolse kinnitamisega kanduksid pealevõetavad jäätmed üleandja jäätmearuandesse "antud teistele" kirjena.

Jäätmete vastuvõtmisel jäätmearuandekohuslasest vastuvõtja mahalaadimiskohas tuleb saatekirjale kanda vastuvõtjaga seotult mahalaadimiskoht (JKK koodiga objekt), et temapoolse kinnitusega kanduksid saatekirjale sisestatud vastuvõetud jäätmed jäätmearuandesse "saadud teistelt" kirjena. Erandlikel juhtudel, kui jäätmed võetakse vastu loastamata asukohas (st JKK objekti pole võimalik valida) siis tuleb saatekirjale kanda mahalaadimiskoha aadress.

Juhul kui vastuvõtja soovib saatekirjale kanda oma mahalaadimiskohas vastuvõetud jäätmete andmed siis saab seda teha kasutades kaaluraporti lisamise REST teenust, mille kohustuslike päringutingimustena tuleb kaasa anda saatekirja unikaalne ID ja mahalaadimiskoha andmed.

Mahalaadimiskohas/-aadressis vastu võetud jäätmete nimekiri ja kaal jäätmekoodide lõikes peab ühtima saatekirjale kantud üleandjate pealelaadimiskohtadest/-aadressidest peale võetud jäätmete summaarsete kogustega jäätmekoodide lõikes.

Juhul kui veetavad jäätmed liigituvad ohtlikuks veoseks (ADR mõistes) siis lisatakse saatekirjale üleantud jäätmetega seotult ADR-i andmed.

# Loogilised andmemudelid

Järgnevalt on püütud kirjeldada siseriiklike jäätmeveo saatekirjade ja jäätmearuandlustoimingute loogilisi andmemudeleid, et anda üldtasemel ülevaade millistest loogilistest osadest ja seostest antud objektid koosnevad.

## Siseriikliku jäätmeveo saatekirja loogiline andmemudel

![Siseriikliku jäätmeveo saatekirja loogiline andmemudel](images/waste-note-logical-data-model.png)

## Siseriikliku jäätmeveo saatekirja olekumudel
![Siseriikliku jäätmeveo saatekirja olekudiagramm](images/waste-note-state-diagram.png)


## Käitlustoimingute loogiline andmemudel

![Käitlustoimingute loogiline andmemudel](images/waste-treatment-action-logical-data-model.png)