# BIND DNS-palvelin
Palvelu on luotu ja konfiguroitu Webmin-liittymästä.

## Vyöhykkeiden luominen
Verkon nimipalvelua ylläpidetään tietokoneella, jossa sijaitsee ensisijainen vyöhyke. Tästä käytetään termiä `Master Zone`. Toinen nimipalvelin voi käyttää tästä tehtyä kopiota, jota kutsutaan termillä `Slave Zone`.

![alt](https://github.com/janimakra/LinuxDNS-DHCP/blob/main/docs/DNS.png?raw=true)

Vyöhykkeen luomisen jälkeen voidaan lisätä IPv4-osoitetietueita (A record) valitsemalla vyöhyke ja painamalla `Add Record to Selected`.

![alt](https://github.com/janimakra/LinuxDNS-DHCP/blob/main/docs/DNS2.png?raw=true)

Osoitetietueesta annettavat tiedot:

![alt](https://github.com/janimakra/LinuxDNS-DHCP/blob/main/docs/DNS3.png?raw=true)

Jos tarvitaan käänteishakutiedot on luotava käänteihakuvyöhyke (reverse lookup zone).

![alt](https://github.com/janimakra/LinuxDNS-DHCP/blob/main/docs/DNS4.png?raw=true)

Vyöhykkeen luomisen jälkeen siihen voidaan alkaa syöttää tietoja. Käytännössä käänteishakuja tarvitaan postipalvelimien yhteydessä. Postia vastaanottava palvelin haluaa selvittää IP-osoitteen perusteella, minkä niminen palvelin sähköpostia lähettää. Tarkoitus on vaikeuttaa roskapostittamista.

![alt](https://github.com/janimakra/LinuxDNS-DHCP/blob/main/docs/DNS5.png?raw=true)

>⚠️ Kun tiedot on syötetty, palvelimen tietokanta pitää päivittää päivityspainikkeella ikkunan oikeasta yläkulmasta.

Palvelimen toiminnan voi tarkistaa oikean koneen (VMWare Host) kautta Windows:n `nslookup`-komennolla

![alt](https://github.com/janimakra/LinuxDNS-DHCP/blob/main/docs/DNS6.png?raw=true)

## Muita verkkoja koskevien kyselyiden välittäminen

DNS-palvelin vastaa vain siitä verkosta, jonka Master-palvelimena se toimii. Muita verkkoja koskevat kyselyt ohjataan eteenpäin. Tämä tehdään määrittelemälle **Forwarder**-palvelimia. Rasekon labraverkoista kyselyt ohjataan edelleen Rasekon sisäisille DNS-palvelimille, jotka löytyvät osoitteista `10.66.0.2` ja `10.66.0.3`. Lisäksi voidaan käyttää oman operaattorin tai esim. Googlen nimipalvelimia, kuten osoitteesta `8.8.8.8` löytyvää DNS-palvelinta. Asetukset tehdään `Forwarding And Transfers`-painikkeella. Se avaa seuraavan ikkunan:

![alt](https://github.com/janimakra/LinuxDNS-DHCP/blob/main/docs/DNS7.png?raw=true)

# Windows Server DNS

Kun luodaan Windows-pohjainen verkko, ensimmäisenä rakennetaan hakemistopalvelu **Active Directory (AD)**. Hakemistopalvelin-roolin yhteydessä asennetaan myös DNS-palvelin. Ensimmäinen AD-palvelin toimii ns. **Global Catalog Server (GC)**-hakemistona ja sen asennuksen yhteydessä luodaan ns. hakemistopuiden metsä (forest). Seuraavat AD-palvelimet lisätään tähän metsään.
