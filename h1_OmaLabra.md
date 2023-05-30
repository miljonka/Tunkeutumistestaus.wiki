Tehtävänanto on Tero Karvisen [Penetration testing](https://terokarvinen.com/2023/tunkeutumistestaus-2023-kevat/) kurssilta. Lähdin tekemään tehtäviä 27.3 pidettyjen oppituntien pohjalta.

### x) Lue ja tiivistä. (Tässä x-alakohdassa ei tarvitse tehdä testejä tietokoneella, vain lukeminen tai kuunteleminen ja tiivistelmä riittää. Tiivistämiseen riittää muutama ranskalainen viiva.) [Darknet Diaries](https://darknetdiaries.com/) tai Herrasmieshakkerit podcast, yksi vapaavalintainen jakso jommasta kummasta. 

Kuuntelin Darknet Diaries jakson #49 nimeltä Elliot. Jakso kertoi ranskalaisesta harmaahattuhakkerista, joka murtautuu ilman lupaa eri sovelluksiin ja palveluihin. Elliot toimii twitterissä nimellä Elliot Alderson (@fs0c131y), jonne hän jakaa julkisesti sovellusten, palveluiden ja webbisivujen tietoturvaan liittyviä riskejä ja haavoittuvaisuuksia. Nimimerkki on saanut inspiraationsa sarjasta nimeltä Mr.Robot, jonka päähenkilö on hakkeri nimeltä Elliot Alderson. Elliot pyrkii sanojensa mukaan tekemään hyvää, ja varoittamaan ihmisiä ja yrityksiä mahdollisista puutteista sovelluksissa ja palveluissa. Hänen tarkoituksena ei ole hyötyä rahallisesti tai vahingoittaa ketään. Podcastissa Elliot sanoo, että ei koe tekevänsä mitään väärää, vaikka murtautuu laittomasti muihin systeemeihin.



### a) Asenna Kali virtuaalikoneeseen & b) Asenna Metasploitable 2 virtuaalikoneeseen

Minulla oli jo entuudestaan asennettu Kali Linux, sekä Metasploitable 2 VirtualBoxiin. 

![2023-03-27_14-19](https://user-images.githubusercontent.com/112076418/227927305-edf4939d-55cd-4341-99ad-9d744cc97d8e.png)

- Kali Linuxin voi ladata osoitteesta https://www.kali.org/get-kali/
- Metasploitable 2 harjoitusmaalin voi ladata esim. osoitteesta https://www.vulnhub.com/entry/metasploitable-2,29/


### c) Tee koneille virtuaaliverkko, jossa 
- **Kali saa yhteyden Internettiin, mutta sen voi laittaa pois päältä**
- **Kalin ja Metasploitablen välillä on host-only network, niin että porttiskannatessa ym. koneet on eristetty intenetistä, mutta ne saavat yhteyden toisiinsa**

Aloitin virtuaaliverkon luomisen lisäämällä verkkoadapterin, jonka avulla Kali ja Metasploitable 2 voivat olla yhteydessä toisiinsa host-only verkossa ilman pääsyä internettiin. 

![2023-03-27_14-34](https://user-images.githubusercontent.com/112076418/227930238-63bf8541-297a-4d91-a661-39835a065d08.png)

Loin VirtualBox Host-Only Ethernet Adapter #2 ja laitoin DHCP Server laatikkoon check merkin, joka jakaa automaattisesti IP-osoitteet. 

![2023-03-27_14-36](https://user-images.githubusercontent.com/112076418/227930733-25c66452-ca20-4508-880a-811ae2ac1383.png)

Seuraavaksi täytyi molempien virtuaalikoneiden asetuksista käydä ottamaan adapterit käyttöön. Kali virtuaalikoneelle tulee kaksi adapteria, sillä haluan sen pääsevän tarvittaessa internettiin. Ensin laitoin Kalin kuntoon:

![Nimetön](https://user-images.githubusercontent.com/112076418/227933558-89c07bde-242d-46b3-b924-6b25efa93819.png)

Sen jälkeen laitoin Metasploitable 2 adapterin:

![2023-03-27_14-52](https://user-images.githubusercontent.com/112076418/227933887-3b5e9089-069b-4588-bfe7-f8c62df6d338.png)

Sitten tärkein eli testaus, että kaikki toimii. Käynnistin molemmat virtuaalikoneet ja kokeilin ensin Kalilla pingata googlea ja katsoa tuleeko vastausta.

![2023-03-27_15-02](https://user-images.githubusercontent.com/112076418/227936165-0642f666-4380-41e0-8173-8595eb936ff5.png)

Vastaus tuli, joten voidaan olettaa, että internet toimii. Sitten kokeilin kytkeä adapterin pois päältä oikeasta alakulmasta hiiren toisella painikkeella kohdasta jossa on kaksi näyttöä:

![2023-03-27_15-04](https://user-images.githubusercontent.com/112076418/227936851-eb6692f3-b5ed-4c23-a059-d3f8c1e8dc60.png)

Adapteri #2 oli adapteri, joka oli tarkoitettu virtuaalikoneiden väliseen yhteyteen, joten kytkin pois adapteri #1 ja kokeilin toimiiko internet vielä:

![2023-03-27_15-06](https://user-images.githubusercontent.com/112076418/227937376-8906718e-5219-4775-a079-b60352b73e42.png)


![2023-03-27_15-08](https://user-images.githubusercontent.com/112076418/227937611-9e61e14d-4550-4378-a958-7245e5d1e171.png)

Tulokset näyttivät, että netti ei toimi, joka oli tässä tapauksessa toivottu tapahtuma! Sitten sama juttu Metasploitable 2 virtuaalikoneella:

![2023-03-27_14-57](https://user-images.githubusercontent.com/112076418/227938573-088b3e2c-3149-4bdd-8f10-51199fc6e47d.png)

Metasploitable 2 virtuaalikoneella ei myöskään päästy nettiin. Seuraavaksi kokeilin skannata Kalilla oman IP-osoite verkon ja katsoa löytyykö Metasploitable 2 samasta verkosta.

![2023-03-27_15-22](https://user-images.githubusercontent.com/112076418/227940698-340a829b-6273-4ba8-a9d8-8cb00a5d711f.png)

Löytyi! Vertailemalla Metasploitable 2:n IP-osoitetta (192.168.56.5) Kalin skannauksen tuloksiin, pystyin olemaan varma, että kyse on samasta koneesta. Pingasin vielä osoitetta varmuuden vuoksi varmistaakseni, että lopputulos on haluttu, eli yhteys Metasploitable 2 virtuaalikoneeseen, mutta ei internettiin:

![2023-03-27_15-32](https://user-images.githubusercontent.com/112076418/227942040-5a7eb4cf-704c-4df2-8cb7-251b4968785c.png)

ja toisinpäin:

![2023-03-27_15-34](https://user-images.githubusercontent.com/112076418/227942419-4e2f6a5a-8396-43af-85e6-dce0291ae02f.png)

Koneet vastaavat toisilleen ilman internettiä, eli host-only verkko toimii halutusti.

###  d) Etsi Metasploitable porttiskannaamalla (db_nmap -sn). Tarkista selaimella, että löysit oikean IP:n - Metasploitablen etusivulla lukee Metasploitable.

Oletin, että minulla oli jo oikea IP-osoite aiemman porttiskannauksen tuloksen perusteella, joten kokeilin suoraan syöttää IP:n 192.168.56.5 selaimen osoitekenttään.

![2023-03-27_15-42](https://user-images.githubusercontent.com/112076418/227943640-180da7a7-180b-4852-b4b2-330533ee53f9.png)


### e) Porttiskannaa Metasploitable huolellisesti (db_nmap -A)

Avasin Metasploit työkalun komennolla `sudo msfconsole` ja skannasin Metasploitable 2:n IP-osoitteen 192.168.56.5 komennolla `db_nmap -A 192.168.56.5`

![2023-03-29_18-33](https://user-images.githubusercontent.com/112076418/228592575-4c31f7d2-f32e-42e5-b605-593eadf69246.png)


![2023-03-27_16-01](https://user-images.githubusercontent.com/112076418/227946454-cf8fea37-5518-4e58-9b49-f8d92fdf50be.png)

Porteista ja niiden palveluista avautuu paljon tietoa, kuten versionumero, jota voidaan hyödyntää, kun etsitään oikeaa exploittia.

Antamalla `services` komennon, sai osoitteen palvelut selkään muotoon:

![2023-03-27_16-15](https://user-images.githubusercontent.com/112076418/227948316-b4463e6b-35f6-4cd8-8625-3a8547e0f07f.png)


###   f) Murtaudu Metasploitablen VsFtpd-palveluun Metasploitilla (search vsftpd, use 0, set RHOSTS - varmista osoite huolella, exploit)

Aloitin etsimällä sopivaa exploittia syöttämällä komennon `search vsftpd`

![2023-03-27_16-17](https://user-images.githubusercontent.com/112076418/227948581-97503c25-a6ce-4cee-b0cc-a67a72bb2dd0.png)

Yksi hyökkäys löytyi! Exploitin description osuus kertoo VSFTPD versionumeron ja se on sama kuin Metasploit 2 koneessa, joka on hyvä juttu sillä suurella todennäköisyydellä exploit toimii. 

Valitsin moduulin komennolla `use 0` ja sitten syötin `options`, että tiedän mitä tietoja minun tulee lisätä, jotta hyökkäys voidaan käynnistää.

![2023-03-27_16-25](https://user-images.githubusercontent.com/112076418/227950690-cb6a2aea-5a2e-426c-b2b5-7022781a12ee.png)

RHOSTS kohtaan piti laittaa kohteen IP-osoite eli: 192.168.56.5. Tämä onnistui komennolla `setg RHOSTS 192.168.56.5`. Setg tekee IP osoitteesta globaalin muuttujan, joten kyseinen exploit käyttää jatkossa aina samaa IP:tä ellei toisin määritetä.

IP-osoitteen asettamisen jälkeen käynnistin hyökkäyksen komennolla: `run`

![kuva](https://user-images.githubusercontent.com/112076418/227952264-12e4e129-50e8-431c-a056-61db466e5f2d.png)

Onnistui! Nytkun olin sisällä ja pystyin syöttämään shell komentoja, niin tein itselleni samalla käyttäjän, jotta voin jatkossakin yhdistää koneelle:

![2023-03-27_16-35](https://user-images.githubusercontent.com/112076418/227954035-a025cff5-4b40-4661-ae23-43849ee783e8.png)

Lopetin metasploit session ja kokeilin yhdistää ssh:n avulla takaisin koneelle:

![2023-03-27_16-43](https://user-images.githubusercontent.com/112076418/227956361-75740a59-c34e-4591-93fa-2c8b227963c0.png)

Nyt minulla oli pääsy koneelle myös SSH-yhteyden avulla juuri tekemälleni käyttäjälle. Otin vielä talteen itselleni listan rekisteröidyistä käyttäjistä, joilla on pääsy koneelle komennolla: `cat /etc/passwd`

![2023-03-29_16-09](https://user-images.githubusercontent.com/112076418/228546580-2a22aaf9-118f-474b-9dbf-960cd107fae4.png)


###  g) vapaaehtoinen: Murtaudu johonkin toiseen Metasploitablen palveluun.

Palasin takaisin msfconsoleen ja syötin komennon `services 192.168.56.5`, jotta pystyin tarkastelemaan kaikkia palveluita ja valitsemaan niistä yhden johon yrittäisin murtautua.

![2023-03-29_18-54](https://user-images.githubusercontent.com/112076418/228596576-d0240690-0c08-4631-8592-d478d017d4a7.png)

Minua kiinnosti kokeilla murtautua mySQL tietokantapalveluun käyttämällä brute-force login exploittia, jonka tarkoituksena on yrittää saada oikea käyttäjätunnus ja salasana selville automaattisesti kokeilemalla niiden eri yhdistelmiä. Käytin tehtävässä apuna [charlesreid1.com](https://charlesreid1.com/wiki/Metasploitable/MySQL) sivulta löytyvää ohjetta, sekä [Javapointin MySQL tutorialia](https://www.javatpoint.com/mysql-tutorial)

Aloitin etsimällä sopivaa hyökkäystä ohjeiden mukaan komennolla `search mysql_login`

![2023-03-29_18-59](https://user-images.githubusercontent.com/112076418/228597926-8f331074-d938-4964-9f7a-305e1d3132b4.png)

Yksi löytyi. Valitsin sen komennolla `use 0` ja syötin `options` komennon, jotta nään mitä asetuksia minun tuli lisätä. 

![2023-03-29_19-00](https://user-images.githubusercontent.com/112076418/228598430-6cb75ebd-5bfd-4aaa-9618-876f7a769f38.png)

Minun piti syöttää kohteen osoite kohtaan RHOSTS, sekä tiedosto kohtaan PASS_FILE, joka sisältää salasanoja, joita hyökkäys kokeilee "root" käyttäjänimen kanssa. Tein työpöydälle simppelin tekstitiedoston nimeltä passwords.txt, jossa oli muutama huono salasana.

![2023-03-29_19-13](https://user-images.githubusercontent.com/112076418/228601574-25d7e791-24c5-4d7f-9e80-336db1847d45.png)

Sitten asetin asetukset ja käynnistin hyökkäyksen.

![2023-03-29_19-15](https://user-images.githubusercontent.com/112076418/228602180-28e31892-7009-46ab-992b-9b617cda944a.png)

Hyökkäys onnistui! MySQL palveluun pääsee sisälle käyttäjällä "root" ilman salasanaa. Metasploit ei suoraan avaa istuntoa, joten kokeilin manuaalisesti kirjautua mySQL palveluun komennolla: `mysql -h 192.168.56.5 -u root`. 

Parametrejä: 

```
-h = host
-u = user, 
-p = password (Tässä tapauksessa ei tarvinnut käyttää salasanaa)
```

![2023-03-29_19-20](https://user-images.githubusercontent.com/112076418/228603397-8347535f-a5ab-4136-97cb-eaf36ee94d19.png)

Pääsin sisälle ja aloin tutkimaan minkälaisiin tietokantoihin pääsin käsiksi syöttämällä SQL komennon `show databases;`

![2023-03-29_19-27](https://user-images.githubusercontent.com/112076418/228605530-fcadf1e0-f4a4-4665-a4c3-a6b0e096eb8c.png)

Päätin kurkistaa owasp10 tietokantaan komennolla `use owasp10;` ja katsomalla minkälaisia pöytiä oli tarjolla komennolla `show tables;`.

![2023-03-29_19-32](https://user-images.githubusercontent.com/112076418/228606752-4da9aba0-9960-4591-bc56-398b07b9f7ab.png)

Accounts pöytä näytti mielenkiintoiselta, joten tulostin kaikki sen tiedot näytölle komennolla: `SELECT * FROM accounts;`

![2023-03-29_19-36](https://user-images.githubusercontent.com/112076418/228607881-fff47d32-a57d-4b46-8c7d-2e884a37e3fb.png)

Jackpot! Selkeällä kirjoituksella käyttäjänimet ja salasanat ovat arvokasta tietoa, joten otin ne talteen. Tämän jälkeen loin itselleni vielä käyttäjän mySQL palveluun, jotta pääsisin jatkossakin sisään. Tämä onnistui komennolla `CREATE USER 'pinokkio'@'192.168.56.3' IDENTIFIED BY 'salasana';` johon piti määrittää käyttäjänimen lisäksi mistä osoitteesta yhteyden voi muodostaa, sekä tunnistautuminen salasanalla, joka tässä tapauksessa oli "salasana". Tarkistin vielä, että lisääminen onnistui syöttämällä komennon `select user from mysql.user;`

![2023-03-29_20-03](https://user-images.githubusercontent.com/112076418/228614171-d7005a09-84d0-434d-9005-56b88b1dd352.png)

Seuraavaksi avasin toisen terminal ikkunan ja kokeilin kirjautua palveluun katsoakseni, että onko minulla pääsy tietokantoihin.

![2023-03-29_20-54](https://user-images.githubusercontent.com/112076418/228626096-ce96e996-348e-4525-9e4c-9ce1a3180c57.png)

Kirjautuminen onnistui, mutta en nähny kaikkia tietokantoja, joten menin takaisin aukiolevaan mySQL istuntoon ja annoin tekemälleni käyttäjälle kaikki oikeudet kaikkiin tietokantoihin komennolla `GRANT ALL PRIVILEGES ON *.* TO 'pinokkio'@'192.168.56.3' WITH GRANT OPTION;`

![2023-03-29_20-58](https://user-images.githubusercontent.com/112076418/228649018-376745a6-7c25-471a-93e3-1b7e905a5e4d.png)

Tämän jälkeen kirjauduin uudelleen sisään ja kun syötin uudelleen `show databases;`


![2023-03-29_22-43](https://user-images.githubusercontent.com/112076418/228650202-7f020b24-b5be-4325-84bb-d700df881758.png)



Onnistui, nyt minulla oli pääsy tietokantoihin myös oman käyttäjän kautta.

### Lähteet

charlesreid1.com https://charlesreid1.com/wiki/Metasploitable/MySQL \
JavaPoint https://www.javatpoint.com/mysql-tutorial \
Tero Karvinen https://terokarvinen.com/2023/tunkeutumistestaus-2023-kevat/




