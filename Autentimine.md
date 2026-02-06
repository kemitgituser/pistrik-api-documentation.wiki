# PISTRIKu API päringute autentimine ja autoriseerimine

PISTRIKu API kõigi teenuste tarbimine eeldab päringu tegija autentimist ja autoriseerimist (edaspidi _autentimine API kihis)_. Lisaks API kihile toimub autentimine päringu liikumise teekonnal päringu algatajast API-ni kokku kolmes kohas: 
1. **Kliendi turvaserveriga ühenduse loomisel** - PISTRIKu API tarbija ehk **kliendi** (nt cURL) ja tarbija turvaserveris (_consumer security server_) registreeritud kliendi alamsüsteemi vahel. Täpselt selgitatud peatükis: [Autentimine x-tee turvaserveris](#autentimine-x-tee-turvaserveris) 
2. **X-tee turvaserverite vahel** - tarbiva ja pakkuva turvaserververi vahelise kahepoolse autentimisega krüpteeritud ühendus luuakse automaatselt turvaserverite poolt vastavalt [x-tee transpordiprotokollile](https://github.com/nordic-institute/X-Road/blob/develop/doc/Protocols/pr-messtransp_x-road_message_transport_protocol.md#21-tls-authentication)
4. **PISTRIKu APIs** - päringu päises oleva võtme kontroll vastu iseteeninduskeskkonnas ettevõtja poolt genereeritud API võtit

Lisaks teostatakse päringu saabumisel teenusepakkuja turvaserverisse ligipääsuõiguse kontrolli eelnevalt turvaserveris salvestatud ligipääsuõigustele (_access control list_), vastavalt [x-tee transpordiprotokollile](https://github.com/nordic-institute/X-Road/blob/develop/doc/UseCases/uc-mess_x-road_member_communication_use_case_model.md#34-uc-mess_03-process-x-road-request-message) ([_16. Verify service access rights_](https://github.com/nordic-institute/X-Road/blob/develop/doc/UseCases/img/uc-mess_annex_a_sequence_diagram_for_messaging.png))

## Autentimine API kihis
Ettevõtjate poolt PISTRIKusse sisestatud ärisaladusena käsitletavale teabele x-tee teenuste kaudu ligipääsuks tuleb igale päringule juurde lisada salajane API võti, mille on ettevõtja eelnevalt iseteeninduskeskkonnas omale genereerinud. 
Antud lahendus põhineb `bearer token authorization` meetodil, st iga HTTP päringu päises peab olema `Authorization: Bearer <yourSecretBearerToken>`. Token-i väärtusena on kasutusel `base64` kodeeringus juhusõne `opaque tokens`.

Kõik PISTRIKu API x-tee päringud peavad sisaldama järgmiseid päiseid:

| Päis | Selgitus | Näidis                                                                                            |
|------|----------|---------------------------------------------------------------------------------------------------|
| **X-Road-Client** | X-tee teenuse tarbija alamsüsteem | `ee-test/GOV/70008658/pistrik-client`                                                             |
| **Authorization** | PISTRIKu iseteeninduskeskkonnas genereeritud API võti | `Bearer qfVhvXbC7vqa3VPnRWWqOqLbB5Oh0XQQd4WFBgrQ5HbCdRBGKxCN1aSvBKmcdbYMmWwR7bZBkI0oOXWdaeFWvg==` |

> [!IMPORTANT]
> **NB!** API võti peab olema genereeritud PISTRIKu iseteeninduskeskkonnas x-tee teenuse tarbija alamsüsteemi omaniku poolt, st x-tee päringu päises olev `clientMemberCode` on võtme genereerinud juriidilise isiku äriregistrikood.

Juhul kui liidestutakse **platvormiteenuse pakkuja vahendusel** siis tuleb täiendavalt juurde lisada `X-Road-Represented-Party` [päis](https://github.com/nordic-institute/X-Road/blob/develop/doc/Protocols/pr-rest_x-road_message_protocol_for_rest.md#43-use-of-http-headers) ja `Authorization:` päises kasutada API võtmena PISTRIKus platvormiteenuse kliendi poolt genereeritud ja antud platvormiteenuse pakkujaga seotud API võtit:

| Päis | Selgitus | Näidis |
|------|----------|--------|
| **X-Road-Client** | Platvormiteenuse pakkuja alamsüsteem | `ee-test/GOV/70008658/pistrik-client` |
| **X-Road-Represented-Party** | Platvormiteenuse pakkuja kliendi (ehk kelle andmeid PISTRIKusse edastatakse) äriregistrikood | `12345678` |
| **Authorization** | PISTRIKu iseteeninduskeskkonnas genereeritud API võti | `Bearer qfVhvXbC7vqadVPnRWWqOqLbBSOh0XQQdCWFBgrQ5HbCdRBGKxCN1aSvBKmcdbYMmWwR7bZBkI0oOXWdaeFWvg==` |

### API võtme genereerimine

API võtmeid saab genereerida PISTRIKuga andmeid vahetada sooviv juriidilise isiku esindaja, kes on PISTRIKu iseteeninduskeskkonda sisse loginud äriregistri esindusõigusega või omab PISTRIKus süsteemisisest volitust `API juurdepääsuhalduse privileegiga.

Ühel juriidilisel isikul võib olla mitu API võtit (et võimaldada API võtmete roteerimist). Lisaks võib iga API võti olla seotud ühe platvormiteenuse pakkujaga, kui PISTRIKuga andmeid masinliidese kaudu vahetada sooviv isik kasutab mõne platvormiteenuse pakkuja teenust.

API võtit saab genereerida menüüpunkti _**API => API juurdepääsuload**_ alt.

![API juurdepääsuloa genereerimine](images/pistrik-ui-api-key-generation-menu-item.png)

> [!CAUTION]
> Turvalisuse tagamiseks kuvatakse API võtme salajane väärtus kasutajale PISTRIKu iseteeninduskeskkonnas vaid üks kord võtme esialgsel genereerimisel. Hiljem pole võimalik varemloodud võtme väärtust vaadata, küll aga saab luua uue võtme väärtuse.

> [!CAUTION]
> Veenduge, et kõrvalised isikud ei pääseks API võtmele ligi! Kuna sellega saab x-tee turvaserveris asjakohast ligipääsu omades, Teie ettevõtte/asutuse nimel PISTRIKus andmeid vaadata, lisada, muuta ja kustutada!

#### Otseliidestuja API võtme genereerimine

![Otseliidestuja API võtme genereerimine](images/pistrik-ui-api-key-individual.png)

#### Platvormiteenuse pakkujale API võtme genereerimine

![Platvormiteenuse pakkujale API võtme genereerimine](images/pistrik-ui-api-key-platform.png)

## Autentimine x-tee turvaserveris

Reeglina tuleb x-tee päringuid käivitava kliendi ja turvaserveri vahel luua kahepoolse autentimisega krüpteeritud ühendus (`mutual TLS authentication` [RFC 8120](https://datatracker.ietf.org/doc/html/rfc8120)).

![mTLS kliendi ja turvaserveri vahel](images/mtls-between-client-and-security-server.png)

Turvaserveri [kasutusjuhendis](https://github.com/nordic-institute/X-Road/blob/develop/doc/Manuals/ug-ss_x-road_6_security_server_user_guide.md#9-communication-with-information-systems) on pikemalt lahti selgitatud vaikeseadistus:

> HTTPS - a.k.a. HTTPS with Client Authentication protocol (default for new clients) should be used to protect against unauthorised communication in addition to potential eavesdropping and interception. Before HTTPS can be used, internal TLS certificates must be created for the information systems and uploaded to the Security Server.
>
> **By default the connection type for all the Security Server clients is set to HTTPS to prevent unauthorised use of the clients.**
>
> It is strongly recommended to keep the connection type of the Security Server owner as HTTPS to prevent Security Server clients from making operational monitoring data requests as a Security Server owner.

Turvaserveri alamsüsteemi poole pöörduva kliendi autentimiseks kasutatava serdi ja privaatvõtme võib ka ise genereerida. Vastav juhend on toodud järgmises peatükis: [Autentimisserdi ja privaatvõtme genereerimine](#autentimisserdi-ja-privaatvõtme-genereerimine) .

### Autentimisserdi ja privaatvõtme genereerimine

X-tee päringuid teostavale kliendile 10-aastase kehtivusajaga autentimissertifikaadi ja privaatvõtme genereerimiseks saab kasutada näiteks `openssl` käsurea töövahendit:
```bash
openssl req -new -newkey rsa:4096 -x509 -sha256 -days 3650 -nodes -out 70008658_TEST_pistrik-client_public_cert.pem -keyout 70008658_TEST_pistrik-client_private.key
```

Genereeritud **sertifikaat** (`70008658_TEST_pistrik-client_public_cert.pem`) tuleb edastada turvaserveri administraatorile ja lisada see PISTRIKu x-tee teenuseid tarbiva alamsüsteemi alla tarbija turvaserveris.

Privaatvõti (`70008658_TEST_pistrik-client_private.key`) koos serdiga tuleb võtta kasutusele x-tee päringuid algatavas klientrakenduses. Näiteks käsurea töövahendi `cURL` näitel:

```bash
curl --location '$consumerSecurityServerUrl' \
--cert 70008658_TEST_pistrik-client_public_cert.pem \
--key 70008658_TEST_pistrik-client_private.key \
--cacert security_server_certificate.pem
```

### Turvaserveri TLS serveri serdi allalaadimine

Selleks, et klientrakendus saaks kontrollida turvaserveri identiteeti on kasutusel turvaserveri autentimiseks serveri TLS sertifikaat. Vaikimisi on kasutusel `self-signed` sertifikaat, mis tuleb klientrakenduses lisada usaldusväärsete serdiväljastajate (CA – certificate authority) alla. Turvaserveri TLS serdi saab alla laadida näiteks käsurea töövahendiga openssl:

```bash
openssl s_client -connect $consumerSecurityServerUrl:443 < /dev/null | sed -ne '/-----BEGIN CERTIFICATE-----/,/-----END CERTIFICATE-----/p' > security_server_certificate.pem
```
> [!IMPORTANT]
> Ülaltoodud `openssl`käsus paikneva turvaserveri aadressi `$consumerSecurityServerUrl` alguses ei tohi olla protokolli `https` osa.