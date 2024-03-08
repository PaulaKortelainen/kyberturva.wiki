# VMWare verkko

VMWaren NAT-verkossa on valmiina TCP/IP-verkon ydinpalvelut. Koulun koneissa verkko on seuraavanlainen:

![VMWareNATVerkko drawio](https://github.com/PaulaKortelainen/kyberturva/assets/115140923/64c591f2-b431-4ba8-b2a0-724e865ca6ac)

## DNS-palvelimet 
DNS-palvelimen tehtävänä on kertoa, mistä IP-osoitteesta palvelin löytyy. Esimerkiksi, jos käyttäjä kirjoittaa selaimen osoiteriville **www.raseko.fi**, selain ottaa yhteyden tietokoneen asetuksissa määriteltyyn DNS-palvelimeen ja kysyy siltä, mikä IP-osoite www.raseko.fi-koneella on. Jos oman koneen asetuksissa määritellään DNS-palvelin ei tiedä vastausta, se välittää kysymyksen eteenpäin seuraavalle DNS-palvelimille. Oletuksena DNS-palvelimena on WMVarenDNS-palvelin. Se välittää kysymyksen edelleen luokan DNS-palvelimille. Jos ne eivät osaa vastata, kysymys menee Rasekon Internet operaattorin DNS-palvelimille.
