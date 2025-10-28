# DHCP-palvelin
Palvelimen tehtävänä on antaa verkon koneille niiden tarvitsemat IP-osoitteet. Webmin-sovelluksessa valitaan Servers-valikosta DHCP Server ja luodaan uusi osoitealue `Add a new subnet`-painikkeella. Määritykset näkyvät seuraavassa esimerkissä, jos jaetaan osoitesarjan osoitteista väli `192.68.231.128 - 240` verkon DHCP-asiakkaille. Yksinkertaisissa testausverkoissa ei erikseen tarvitse määritellä erillisiä osoitevarantoja (Address Pool). Suuremmissa yritysverkoissa ja erityisesti releointiagentteja käytettäessä, niitä tarvitaan.

![alt](https://github.com/janimakra/LinuxDNS-DHCP/blob/main/docs/DCHP.png?raw=true)

Jaettavien IP-osoitteiden ja maskin lisäksi tarvitaan tiedot mm. reittimien ja nimipalvelimien IP-osoitteista. Ne saadaan määriteltyä `Edit Client Options`-painikkeella:

![alt](https://github.com/janimakra/LinuxDNS-DHCP/blob/main/docs/DHCP2.png?raw=true)