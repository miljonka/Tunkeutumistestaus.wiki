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

Tulokset näyttivät, että netti ei toimi, joka oli tässä tapahuksessa toivottu tapahtuma! Sitten sama juttu Metasploitable 2 virtuaalikoneella:

![2023-03-27_14-57](https://user-images.githubusercontent.com/112076418/227938573-088b3e2c-3149-4bdd-8f10-51199fc6e47d.png)

Metasploitable 2 virtuaalikoneella ei myöskään päästy nettiin. Seuraavaksi kokeilin skannata Kalilla oman IP-osoite verkon ja katsoa löytyykö Metasploitable 2 samasta verkosta.

![2023-03-27_15-22](https://user-images.githubusercontent.com/112076418/227940698-340a829b-6273-4ba8-a9d8-8cb00a5d711f.png)

Löytyi! Vertailemalla Metasploitable 2:n IP-osoitetta (192.168.56.5) Kalin skannauksen tuloksiin, pystyin olemaan varma, että kyse on samasta koneesta. Pingasin vielä osoitetta varmuuden vuoksi varmistaakseni, että lopputulos on haluttu, eli yhteys Metasploitable 2 virtuaalikoneeseen, mutta ei internettiin:

![2023-03-27_15-32](https://user-images.githubusercontent.com/112076418/227942040-5a7eb4cf-704c-4df2-8cb7-251b4968785c.png)

ja toisinpäin:

![2023-03-27_15-34](https://user-images.githubusercontent.com/112076418/227942419-4e2f6a5a-8396-43af-85e6-dce0291ae02f.png)

Koneet vastaavat toisilleen ilman internettiä, eli host-only verkko toimii halutusti.

###  d) Etsi Metasploitable porttiskannaamalla (db_nmap -sn). Tarkista selaimella, että löysit oikean IP:n - Metasploitablen etusivulla lukee Metasploitable.

Oletin, että minulla oli jo oikea IP-osoite, joten kokeilin suoraan syöttää IP:n 192.168.56.5 selaimen osoitekenttään.

![2023-03-27_15-42](https://user-images.githubusercontent.com/112076418/227943640-180da7a7-180b-4852-b4b2-330533ee53f9.png)

### e) Porttiskannaa Metasploitable huolellisesti (db_nmap -A)

Avasin Metasploit työkalun komennolla `sudo msfconsole` ja skannasin Metasploitable 2:n IP-osoitteen 192.168.56.5 komennolla `db_nmap -A 192.168.56.5`


![2023-03-27_16-01](https://user-images.githubusercontent.com/112076418/227946454-cf8fea37-5518-4e58-9b49-f8d92fdf50be.png)

Porteista ja niiden palveluista avautuu paljon tietoa, kuten versionumero, jota voidaan hyödyntää, kun etsitään oikeaa exploittia.

Antamalla `services` komennon, sai osoitteen palvelut selkään muotoon:

![2023-03-27_16-15](https://user-images.githubusercontent.com/112076418/227948316-b4463e6b-35f6-4cd8-8625-3a8547e0f07f.png)


###   f) Murtaudu Metasploitablen VsFtpd-palveluun Metasploitilla (search vsftpd, use 0, set RHOSTS - varmista osoite huolella, exploit)

Aloitin etsimällä sopivaa exploittia syöttämällä komennon `search vsftpd`

![2023-03-27_16-17](https://user-images.githubusercontent.com/112076418/227948581-97503c25-a6ce-4cee-b0cc-a67a72bb2dd0.png)

Yksi exploit löytyi! Exploitin description osuus kertoo VSFTPD versionumeron ja se on sama kuin Metasploit 2 koneessa, joka on hyvä juttu sillä kyseistä haavoittuvuutta ei ole välttämättä ehditty vielä korjata. 

Valitsin moduulin komennolla `use 0` ja sitten syötin `options`, että tiedän mitä tietoja minun tulee lisätä, jotta hyökkäys voidaan käynnistää.

![2023-03-27_16-25](https://user-images.githubusercontent.com/112076418/227950690-cb6a2aea-5a2e-426c-b2b5-7022781a12ee.png)

RHOSTS kohtaan piti laittaa kohteen IP-osoite eli: 192.168.56.5. Tämä onnistui komennolla `setg RHOSTS 192.168.56.5`. Setg tekee IP osoitteesta globaalin muuttujan, joten exploitit käyttävät jatkossa aina samaa IP:tä ellei toisin määritetä.

IP-osoitteen asettamisen jälkeen käynnistin hyökkäyksen komennolla: `run`

![kuva](https://user-images.githubusercontent.com/112076418/227952264-12e4e129-50e8-431c-a056-61db466e5f2d.png)

Onnistui! Nytkun olin sisällä ja pystyin syöttämään shell komentoja, niin tein itselleni samalla käyttäjän, jotta voin jatkossakin yhdistää koneelle:

![2023-03-27_16-35](https://user-images.githubusercontent.com/112076418/227954035-a025cff5-4b40-4661-ae23-43849ee783e8.png)

Lopetin metasploit session ja kokeilin yhdistää ssh:n avulla takaisin koneelle:

![2023-03-27_16-43](https://user-images.githubusercontent.com/112076418/227956361-75740a59-c34e-4591-93fa-2c8b227963c0.png)

Nyt minulla oli pääsy koneelle myös SSH-yhteyden avulla juuri tekemälleni käyttäjälle. Otin vielä talteen itselleni listan rekisteröidyistä käyttäjistä, joilla on pääsy koneelle komennolla: `cat /etc/passwd`

![2023-03-29_16-09](https://user-images.githubusercontent.com/112076418/228546580-2a22aaf9-118f-474b-9dbf-960cd107fae4.png)





###  g) vapaaehtoinen: Murtaudu johonkin toiseen Metasploitablen palveluun.
