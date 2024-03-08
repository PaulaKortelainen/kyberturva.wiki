# VMWare verkko

VMWaren NAT-verkossa on valmiina TCP/IP-verkon ydinpalvelut. Koulun koneissa verkko on seuraavanlainen:

![VMWareNATVerkko2 drawio](https://github.com/PaulaKortelainen/kyberturva/assets/115140923/7917799f-c59c-4ef0-a380-9426f88e6892)

## DNS-palvelimet 
DNS-palvelimen tehtävänä on kertoa, mistä IP-osoitteesta palvelin löytyy. Esimerkiksi, jos käyttäjä kirjoittaa selaimen osoiteriville **www.raseko.fi**, selain ottaa yhteyden tietokoneen asetuksissa määriteltyyn DNS-palvelimeen ja kysyy siltä, mikä IP-osoite www.raseko.fi-koneella on. Jos oman koneen asetuksissa määritellään DNS-palvelin ei tiedä vastausta, se välittää kysymyksen eteenpäin seuraavalle DNS-palvelimille. Oletuksena DNS-palvelimena on WMVarenDNS-palvelin. Se välittää kysymyksen edelleen luokan DNS-palvelimille. Jos ne eivät osaa vastata, kysymys menee Rasekon Internet operaattorin DNS-palvelimille.
