# VMWare verkko

VMWaren NAT-verkossa on valmiina TCP/IP-verkon ydinpalvelut. Koulun koneissa verkko on seuraavanlainen:

![VMWareNATVerkko3 drawio](https://github.com/PaulaKortelainen/kyberturva/assets/115140923/f58f3ac9-9a17-46bb-b20c-1c97024089c3)

## DNS-palvelimet 
DNS-palvelimen tehtävänä on kertoa, mistä IP-osoitteesta palvelin löytyy. Esimerkiksi, jos käyttäjä kirjoittaa selaimen osoiteriville **www.raseko.fi**, selain ottaa yhteyden tietokoneen asetuksissa määriteltyyn DNS-palvelimeen ja kysyy siltä, mikä IP-osoite www.raseko.fi-koneella on. Jos oman koneen asetuksissa määritellään DNS-palvelin ei tiedä vastausta, se välittää kysymyksen eteenpäin seuraavalle DNS-palvelimille. Oletuksena DNS-palvelimena on WMVarenDNS-palvelin. Se välittää kysymyksen edelleen luokan DNS-palvelimille. Jos ne eivät osaa vastata, kysymys menee Rasekon Internet operaattorin DNS-palvelimille.

Kun rakennetaan Windows-toimialue (domain), ensin asennetaan hakemistopalvelin (Active Directory), jonka asennuksen yhteydessä luodaan toimialueen DNS-palvelin. Kaikissa toimialueeseen liitettävissä koneissa ensisijaisena DNS-palvelimena pitää olla tämän palvelimen IP-osoite. Esimerkin tapauksessa `192.168.196.10` . Jotta AD:n DNS-palvelin löytäisi luokan DNS-palvelimet, sen asetuksiin on määriteltävä **forwarder**-palvelimiksi luokan DNS-palvelimet `10.66.0.2` ja `10.66.0.3` . Forwarder-palvelimiksi voi tarvittaessa myös määritellä VMWaren DNS-palvelimen `102.68.196.2`, koska siitä on forward-määritys luokan palvelimiin.
