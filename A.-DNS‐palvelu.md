# BIND DNS-palvelin
Palvelu on luotu ja konfiguroitu Webmin-liittymästä.

## Vyöhykkeiden luominen
Verkon nimipalvelua ylläpidetään tietokoneella, jossa sijaitsee ensisijainen vyöhyke. Tästä käytetään termiä `Master Zone`. Toinen nimipalvelin voi käyttää tästä tehtyä kopiota, jota kutsutaan termillä `Slave Zone`.
![alt](https://github.com/janimakra/LinuxDNS-DHCP/blob/main/docs/DNS.png?raw=true)

Vyöhykkeen luomisen jälkeen voidaan lisätä IPv4-osoitetietueita (A record) valitsemalla vyöhyke ja painamalla `Add Record to Selected`.
![alt](https://github.com/janimakra/LinuxDNS-DHCP/blob/main/docs/DNS2.png?raw=true)

Osoitetietueesta annettavat tiedot:
![alt](https://github.com/janimakra/LinuxDNS-DHCP/blob/main/docs/DNS3.png?raw=true)

