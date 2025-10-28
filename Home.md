#Käyttöjärjestelmän asennus

VMWare-virtuaalikoneeseen on asennettu **Debian 13.1**. Virtuaalikone on tehtu oletusasetuksin. Käyttöjärjestelmä on luotu seuraavilla asetuksilla:

|konenimi |`debian-dns-dhcp`|
|---|---|
verkkoalue|`net2.intra`
root-käyttäjän salasana|`Q2werty7`
ensimmäinen käyttäjä|Jani Makinen
ensimmäisen käyttäjän tunnus|`janim`
IP-osoite|`192.168.231.111/24`
DNS-palvelimet|`10.66.0.2`
Reititin|`192.168.231.2`

Virtuaalikone toimii `vmnet2`-verkossa, jossa ei ole DNS-palvelua tai DHCP-palvelinta. Verkossa on NAT-palvelin, joka mahdollistaa internetink käyttämisen. Tämän koneen tarkoitus on tuottaa nämä puuttuvat palvelut.

Asennuskieli on US-englanti, maa- ja näppäimistöasetukset Suomi.

# Toimet käyttöjärjestelmän asennuksen jälkeen

1. Lisätään ensimmäinen käyttäjä sudoers-ryhmään pääkäyttäjänä:
```
su -
usermod -aG sudo janim
```
Lisäyksen jälkeen kirjaudutaan ulos tai käynnistetään kone uudelleen.

2. Poistetaan näytön lukitus pois käytöstä joko virranhallinta-asetuksista tai komennolla:
```
gsettings set org.gnome.desktop.session idle-delay 0
```
>⚠️ Edellinen komento suoritetaan peruskäyttäjänä.

3.Otetaan `curl`-komento käyttöön:
```
sudo apt install curl
```

4.Asennetaan Webmin-hallintasovellus
Haetaan tarvittavat komponentit webimin-repositoriosta
```
curl -o webmin-setup-repo.sh https://raw.githubusercontent.com/webmin/webmin/master/webmin-setup-repo.sh
sudo sh webmin-setup-repo.sh
```

5.Varsinainen asennus tehdään komennolla
```
sudo apt-get install --install-recommends webmin usermin
```

Asennuksen onnistuminen testataan selaimella url-osoitteessa `https://192.168.231.111:10000`. Webmin-palvelimella on sen itse myöntämä varmenne (certificate), minkä aitoutta selain ei pysty varmentamaan. Tästä syystä on erikseen sallittava sivustoon siirtyminen.