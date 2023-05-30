Tehtävänanto on Tero Karvisen [Penetration testing](https://terokarvinen.com/2023/tunkeutumistestaus-2023-kevat/) kurssilta. Lähdin tekemään tehtäviä 2.4 pidettyjen oppituntien pohjalta. Kaikki tehtävät on tehty Kali Linuxilla.

### x) Lue ja tiivistä. (Tässä x-alakohdassa ei tarvitse tehdä testejä tietokoneella, vain lukeminen tai kuunteleminen ja tiivistelmä riittää. Tiivistämiseen riittää muutama ranskalainen viiva.) 

**PortSwigger: [SQL injection](https://portswigger.net/web-security/sql-injection)** 

- Artikkeli kertoo mikä SQL injektio on, sekä miten ja miksi SQL injektio toimii.
- Artikkelissa on myös ohjeita injektiolta suojautumiseen.

Tiivistettynä SQL injektio on kyselylausekkeen manipulointia, jonka tarkoituksena on muuttaa logiikkaa, jolla lauseke toimii ja sitä kautta pääsemään käsiksi esimerkiksi arvokkaisiin tietokantojen tietoihin, kuten käyttäjätietoihin. Esimerkkinä lauseke `SELECT * FROM users WHERE username = 'administrator'--' AND password = ''`, jolla hyökkääjä pääsee sisään administator käyttäjälle ilman salasanaa syöttämällä käyttäjäksi `administrator'--`, sillä `--` on merkki kommentista, joka sivuuttaa kokonaan salasanan tarkastuksen.

Kun kehitetään sovelluksia, on hyvä ottaa huomioon, mitä käyttäjä voi syöttää kenttiin. Allaoleva rakenne estää hyökkääjää muuttamasta lausekkeen rakennetta, sillä käyttäjän syöttämä tieto menee yhtenä Stringinä kohtaan `?`

```
PreparedStatement statement = connection.prepareStatement("SELECT * FROM products WHERE category = ?");
statement.setString(1, input); \
ResultSet resultSet = statement.executeQuery();
```

**PortSwigger: [Cross-site scripting](https://portswigger.net/web-security/cross-site-scripting)**

- Artikkeli kertoo mitä XSS on, minkä tyyppisiä XSS hyökkäyksiä on ja miten hyökkäykset toimivat.
- Artikkelissa on myös ohjeita hyökkäyksiltä suojautumiseen.

XSS eli Cross-site scripting on hyökkäys, jossa manipuloidaan webbisivua lähettämään käyttäjilleen haitallista koodia muiden käyttäjien selaimiin esimerkiksi selaimen osoitekentän kautta. 

Esimerkki manipuloidusta URLista: 
```
https://insecure-website.com/status?message=<script>/*+Bad+stuff+here...+*/</script> <p>Status: <script>/* Bad stuff here... */</script></p>`
``` 
Jos käyttäjä vierailee kyseisellää sivulla, hyökkäys käynnistyy käyttäjän selaimen kautta ja voi saada aikaan epätoivottuja tapahtumia.

Yksi tapa, jolla XSS hyökkäyksiltä voi suojautua on filtteröimällä käyttäjien syöttämiä tietoja niin, että kaikki HTML koodi poistetaan ennenkuin ne menevät eteenpäin esimerkiksi sivustolle tai tietokantaan.


### a) ZAP! Asenna ZAP välimiesproxy ja näytä, että pystyt sieppaamaan liikennettä selaimesta.

ZAP:in asennus onnistui terminalista käsin komennolla `sudo apt-get install zaproxy` (https://www.kali.org/tools/zaproxy/). Käynnistin ZAP:in terminalista komennolla `zaproxy`. Kun ohjelma oli käynnistynyt, käynnistin Firefoxin ZAPin ylävalikosta, joka oli valmiiksi määritelty kulkemaan ZAPin kautta.

![2023-04-10_14-46](https://user-images.githubusercontent.com/112076418/230895773-51d97db5-eee9-4fa8-8142-7d55e08def22.png)

Menin selaimella testimielessä Youtubeen ja syötin hakuun sanan vuohi ja katsoin tulokset ZAP:ista. 

![2023-04-10_18-25](https://user-images.githubusercontent.com/112076418/230932726-082f526a-947e-4187-9fb2-b47d85643c01.png)


ZAP:iin alkoi vyörytä tietoa liikenteestä. Pystyin näkemään ZAP:ista sivut ja hakusanat, joita selaimesta on syötetty.

![2023-04-10_15-04](https://user-images.githubusercontent.com/112076418/230898568-ee0ae240-1643-4988-be1c-66fe93150e52.png)


### b) Totally Legit Sertificate. Asenna ZAP:n generoima CA-sertifikaatti selaimeen ja osoita testillä, että pystyt sieppaamaan HTTPS-salakirjoitettua liikennettä.

Aloitin generoimalla itselleni CA-sertifikaatin ZAP:in `Tools > Options` valikosta ja navigoimalla Network välilehdelle. Tallensin sertifikaatin painamalla Save. 

![2023-04-10_15-31](https://user-images.githubusercontent.com/112076418/230903403-4e8fe695-23cc-4a9e-b066-7a7472a93cf8.png)

Sitten menin Firefoxin selainasetuksiin ja etsin Privacy & Security välilehdeltä kohdan Certificates, josta painoin View Certificates

![2023-04-10_15-46](https://user-images.githubusercontent.com/112076418/230904177-411c6f4d-fae5-4691-a51c-b3af7f482f77.png)

Lisäsin sertifikaattitiedoston painamalla Import ja sitten OK. 

![2023-04-10_15-49](https://user-images.githubusercontent.com/112076418/230906239-9a2ab891-f4c5-451d-a45f-0e52e14654ee.png)

Sitten piti vielä asettaa proxy, joka ohjaa liikenteen ZAP:in kautta. Tähän latasin [FoxyProxy](https://addons.mozilla.org/en-US/firefox/addon/foxyproxy-standard/?utm_source=addons.mozilla.org&utm_medium=referral&utm_content=search) Firefox laajennuksen, johon asetin osoitteeksi 127.0.0.1 ja portiksi 8080. 

![2023-04-10_15-57](https://user-images.githubusercontent.com/112076418/230906165-8fb44b34-dda3-4bd7-8152-73aa49a0a394.png)

Proxyasetuksia voi myös muuttaa Firefoxin asetuksista, mutta FoxyProxy on kätevämpi ja nopeampi, joten käytin tässä tehtävässä sitä.

![2023-04-10_15-56](https://user-images.githubusercontent.com/112076418/230905420-e19263e5-3bf7-4864-a2fe-58e50f0765e4.png)

Lopputuloksena:

![2023-04-10_16-11](https://user-images.githubusercontent.com/112076418/230907621-575d85f3-e9f9-4ec5-aa31-a21269cc835b.png)

Kirjotin googleen sanan `testihaku` ja katsoin ZAP:ista, sainko liikenteen kaapattua ja sainhan minä. ZAP näyttää sivun google ja haetun hakusanan onnistuneesti.

![2023-04-10_18-21](https://user-images.githubusercontent.com/112076418/230931645-2067bd19-ebba-4200-b433-cb2cb239c3c5.png)

### c) Intercept. Pysäytä hakupyyntö, muokkaa sitä ja päästä se palvelimelle.

Käytin tässä tehtävässä Metasploitable 2 harjoitusmaalin Mutillidae websovellusta. Halusin rekisteröidä sivulle käyttäjän ja muokata lähetettyä lomaketta ZAP:illa.


![2023-04-10_21-15](https://user-images.githubusercontent.com/112076418/230965586-f3b09716-02ea-410d-af40-0005d73c3c3c.png)

Menin ZAP ohjelmaan ja painoin vihreä pallukkaa, joka pysäyttää tulevat kaikki pyynnöt ja vastaukset

![2023-04-10_21-19](https://user-images.githubusercontent.com/112076418/230992225-cf028bc1-19ea-4e00-b1be-a75616f6fdf1.png)

Sitten menin selaimeen ja syötin kenttiin tiedot ja painoin Create account

![2023-04-10_21-01](https://user-images.githubusercontent.com/112076418/230963817-1045b30f-846e-4f15-afc2-5476b830c585.png)

Tämän jälkeen selaimessa ei tapahtunut mitään, koska ZAP pysäyttää liikenteen ja tulostaa lomakkeen syötetyt tiedot näytölle. Nimesin "oikea poika" kohdan nimellä "feikki poika" ja päästin pyynnön takaisin palvelimelle Play napista.

![2023-04-10_21-03](https://user-images.githubusercontent.com/112076418/230963825-74ab8a55-3a9a-4255-9d93-6d56e74efe7e.png)

Käyttäjä luotu ja sain onnistuneesti muutettua lomakkeen tietoja ZAP:in avulla.

![2023-04-10_23-39](https://user-images.githubusercontent.com/112076418/230994053-062b9f91-0b21-4274-9a88-9e919e79a6e7.png)






### d) Vuohi. [Asenna WebGoat](https://terokarvinen.com/2020/install-webgoat-web-pentest-practice-target/) ja kokeile, että pääset kirjautumaan sisään.

Aloitin WebGoat harjoitusmaalin asennuksen tehtävänannossa olevalla Tero Karvisen [Asenna WebGoat](https://terokarvinen.com/2020/install-webgoat-web-pentest-practice-target/) ohjeella.

Ensin asensin tarvittavat ja muutamat hyödylliset työkalut ohjeen mukaisesti
```
$ sudo apt-get update
$ sudo apt-get -y install openjdk-11-jre ufw wget bash-completion
```
`openjdk-11-jre` tarvitaan, jotta koneella voidaan ajaa Java sovelluksia, joka tässä tapauksessa WebGoat on. \
`ufw` on tulimuuri, joka laitetaan päälle tässä harjoituksessa komennolla `$ sudo ufw enable` \
`wget` mahdollistaa tiedostojen lataamisen nettisivuilta. Esimerkiksi `wget http://esimerkki.com/tiedosto.txt`  \
`bash-completion` mahdollistaa komentojen automaattisen täytön tabulaattorilla.

Seuraavaksi latasin WebGoat serverin Tero Karvisen sivuilta ja kokeilin käynnistin sen.
```
$ wget https://terokarvinen.com/2020/install-webgoat-web-pentest-practice-target/webgoat-server-8.0.0.M26.jar
```
![2023-04-09_15-56](https://user-images.githubusercontent.com/112076418/230773876-4a47a117-e899-46f3-8642-6c5788b96add.png)

Sitten kokeilin käynnistää WebGoatin komennolla `$ java -jar webgoat-server-8.0.0.M26.jar`. Sain virheilmoituksen, jossa portti 8080 on jo käytössä. 

![2023-04-09_16-00](https://user-images.githubusercontent.com/112076418/230774007-a8c5e0f5-9f91-465f-ad39-1659fd7b5d88.png)

Tämä johtui siitä, että ZAP oli taustalla pyörimässä ja kuunteli jo porttia 8080. Määritin WebGoatin käyttämään toista porttia https://github.com/WebGoat/WebGoat/issues/1216 ohjeen mukaisesti. Asetin uudeksi portiksi 8081 ja kokeilin käynnistää WebGoatin uudestaan komennolla: `$ WEBGOAT_PORT=8081 java -jar webgoat-server-8.0.0.M26.jar`.

![kuva](https://user-images.githubusercontent.com/112076418/230786028-cbfbe89b-6895-47b0-857a-0896295180a8.png)

Nyt ei tullut virheilmoituksia ja WebGoat oli terminalin mukaan käynnistetty. Tarkistin asian menemällä selaimessa sivulle http://localhost:8081/WebGoat/

![2023-04-09_20-05](https://user-images.githubusercontent.com/112076418/230786386-77d1e5f4-441a-42ca-8bb6-a1d8b59285de.png)

Toimii. Sitten tein itselleni käyttäjän ja hyväksyin ehdot.

![2023-04-09_20-09_1](https://user-images.githubusercontent.com/112076418/230786565-015a0ed8-3aed-4ed9-b6e9-88380cbd35ef.png)

Nyt minulla oli WebGoat onnistuneesti asennettuna ja pääsin näkymään, josta voin lähteä tekemään seuraavia tehtäviä.

![2023-04-09_20-10](https://user-images.githubusercontent.com/112076418/230786553-200f52bd-93cf-4f3b-8b9f-244ddb9bfff1.png)

    
### e) Vauvavuohi. Ratkaise WebGoatista tehtävät "HTTP Basics" ja "Developer tools". Katso vinkit alta.

HTTP Basics lesson 1 kertoo lyhyesti kuinka HTTP toimii. GET on käytössä silloin kun halutaan vastaanottaa tietoa esim. nettisivujen ja kuvien katseleminen, kun taas POST silloin kun lähetetään tietoa esim. käyttäjän rekisteröiminen lomakkeen avulla.

HTTP Basics lesson 2 & 3

Ensimmäisessä tehtävässä piti vain kirjoittaa kenttään nimi. Painamalla `Go!` nimi kääntyi takaperin. 

![2023-04-10_13-51](https://user-images.githubusercontent.com/112076418/230888302-ea7fe62a-1172-484e-8772-defb0f0f56e2.png)

Lesson 2 käytti harjoituksessa POST käskyä, sillä nimi oli syöttämäni tieto palvelimelle. Magic numberin etsimiseen löysin apua sivustolta https://docs.cycubix.com/web-application-security-essentials/solutions/general/http-basics/http-basics-3. Painamalla F12, aukesi Developer tools konsoli, jonka Inspector osiosta pystyi hakemaan tietoja hakusanalla. Magic number on jokaisella kerralla uniikki, kun sivu päivitetään.

![2023-04-10_13-57](https://user-images.githubusercontent.com/112076418/230889106-794dd8b8-a298-4cc5-8bd6-2d9522cf9a7b.png)

Developer tools 1-3 osiot alustivat kuinka lähdekoodi ja muotoilut nettisivuilla toimivat. Lisäksi muutamia esimerkkejä siitä, kuinka syöttää konsoliin omia komentoja.

Tehtävässä 4 piti avata developer tools (F12) ja sieltä mennä konsoli välilehdelle ja sitten syöttää javascript funktio `webgoat.customjs.phoneHome()`. Vastauksena sain random numeroyhdistelmän, joka piti lähettää palvelimelle.

![2023-04-10_14-26](https://user-images.githubusercontent.com/112076418/230893027-764d7331-779c-47d9-ba0c-3d91da465c6b.png)

Viimeisessä tehtävässä hain taas hakupalkista tehtävässä haettua numerosarjaa nimeltä networkNum, jonka löydettäni syötin kenttään.
(F12 > Inspector > #networkNum)

![2023-04-10_14-38](https://user-images.githubusercontent.com/112076418/230894534-86038cc4-dccd-4a65-a2dd-d032a8985c20.png)

### f) SELECT * FROM student. Ratkaise [SQLZoo:sta](https://sqlzoo.net/wiki/SQL_Tutorial): 0 SELECT basics, 2 SELECT from World kohdat 1-5.
    
Aloitin menemällä sivulle https://sqlzoo.net/wiki/SELECT_basics. 0 SELECT basics osion tehtävät olivat esimerkkilauseita, joihin piti täyttää ohjeistetut kohdat.

`SELECT population FROM world WHERE name = 'France'` lauseke piti muuttaa niin, että saatiin näkyviin väkiluku maasta 'Germany' \
![2023-04-10_12-33](https://user-images.githubusercontent.com/112076418/230875709-653dc818-e3a7-4b44-aaaf-a06816861f30.png)

`SELECT name, population FROM world WHERE name IN ('Brazil', 'Russia', 'India', 'China');` lauseke piti muuttaa niin, että saatiin näkyviin nimi ja väkiluku maista 'Sweden', 'Norway' ja 'Denmark' \
![2023-04-10_12-33_1](https://user-images.githubusercontent.com/112076418/230875742-3f6a8b35-cdbd-4bb7-8c4c-9fdccc7c0cfd.png)


`SELECT name, area FROM world WHERE area BETWEEN 250000 AND 300000` lauseke piti muuttaa niin, että saatiin näkyviin maan nimi, sekä maan alueen neliömetrit väliltä 200000 ja 250000. \
![2023-04-10_13-23](https://user-images.githubusercontent.com/112076418/230884024-f0f84041-7767-4f04-8fc6-917e0d275de1.png)

2 SELECT from World osion tehtävät olivat samantyyppisiä SELECT lausekkeiden tekemistä, tällä kertaa ilman valmiiksi muokattavaa malliesimerkkiä ensimmäistä tehtävää lukuunottamatta. Jokaisessa tehtävässä oli selkeät ohjeet ja linkit lisäohjeisiin ja esimerkkeihin.

Ensimmäisessä tehtävässä ei pitänyt itse tehdä muuta kuin painaa Submit SQL nappia ja tarkastella tuloksia. 

![2023-04-10_11-08](https://user-images.githubusercontent.com/112076418/230857507-070fcb3b-6bd7-4e83-af27-d7d8de98521e.png)

Toisessa tehtävässä piti kirjoittaa lauseke, joka tulostaa maan nimen, joissa väestöluku on vähintään 200 miljoonaa. \
`SELECT name FROM world WHERE population > 200000000` \
![2023-04-10_13-22](https://user-images.githubusercontent.com/112076418/230883886-c5b7d5a6-e218-4ed5-8d88-28d87625708f.png)

Kolmannessa tehtävässä piti rakentaa lauseke, joka tulostaa nimen ja GDP(bruttokansantuote) lukeman per asukas niistä maista, joissa väestöluku on yli 200 miljoonaa. Lukema saadaan jakamalla maan GDP lukema väestöluvulla. `SELECT name, GDP / population FROM world WHERE population > 200000000` \
![2023-04-10_11-26](https://user-images.githubusercontent.com/112076418/230863202-9d3e2108-a503-4804-a860-ef58ae3bb966.png)

Neljännessä tehtävässä piti rakentaa lauseke, joka tulostaa Etelä-Amerikan maiden väestöluvut miljoonittain. `SELECT name, population / 1000000 FROM world WHERE continent = 'South America'` \
![2023-04-10_11-29](https://user-images.githubusercontent.com/112076418/230864181-4b240557-0366-471a-a7e9-03d836ba561f.png)

Viides tehtävä oli hyvin samankaltainen aikaisemman osion tehtävän kanssa. `SELECT name, population FROM world WHERE name IN ('France', 'Germany', 'Italy');` joka tulostaa maat ja väestöluvun syötetyistä maista.
![2023-04-10_11-29_1](https://user-images.githubusercontent.com/112076418/230864193-f6057754-b2ae-4e16-adc2-af7548fb9c9f.png)

### g) Ratkaise WebGoatista:
        A1 Injection (intro)
        A2 Broken authentication:
            Authentication bypasses: 2 2FA Password Reset
        A3 Sensitive data exposure
            Insecure Login: 2 Let's try
        A7 Cross Site Scripting (XSS): Cross site scripting
            2 What is XSS?
            7 Try It! Reflected XSS
        A8:2013 Request Forgeries:
            Cross-Site Request Forgeries
                3 "Basic Get CSRF Exercise"
                4 "Post a review on someone else’s behalf".

### A1 Injection (intro)

Tässä osiossa raportoin ratkaisemani tehtävät SQL injection intro osiosta.

(2) tehtävässä piti saada Bob Francon osastoalue tietokannasta. Kokeilin simppeliä lauseketta, joka valitsee osastoalueen userid:n mukaan. 
```
SELECT department FROM employees WHERE userid=96134;
```
![2023-04-11_10-06](https://user-images.githubusercontent.com/112076418/231086434-348a05b8-0534-495f-8dfc-7741241801d6.png)

(3) tehtävässä Tobi Barnetin osasto piti muuttaa Sales osastoksi. Apua lauseen rakenteeseen sain Show hints napista.
```
UPDATE employees SET department = 'Sales' WHERE userid=89762;
```

![2023-04-11_10-12](https://user-images.githubusercontent.com/112076418/231086484-76433762-3f39-4271-bd94-6d32afc3cea6.png)

![2023-04-11_10-12_1](https://user-images.githubusercontent.com/112076418/231086492-baaf9e6b-80ef-49e6-abbd-59b26c92f99f.png)

(4) tehtävässä piti lisätä employees pöytään uusi sarake nimeltä phone.
```
ALTER TABLE employees ADD phone varchar(20);
```

![2023-04-11_10-16](https://user-images.githubusercontent.com/112076418/231086495-933271fe-6e2c-4069-8ba7-1ab30b71ee4d.png)

(5) tehtävässä piti antaa käyttäjälle UnauthorizedUser käyttöoikeuden pöytien muokkaamiseen.
```
GRANT ALTER TABLE TO UnauthorizedUser;
```
![2023-04-11_10-39](https://user-images.githubusercontent.com/112076418/231090428-78f5ffa2-0aff-4d29-b72b-d6b71d2c4098.png)

(9) tehtävässä piti rakentaa lauseke, jolla saisi tulostettua kaikki käyttäjät listata.

```
SELECT * FROM user_data WHERE first_name = 'John' and last_name = '' or '1' = '1'
```
Lauseke toimii koska '1' = '1' on TOSI, eikä etu- tai sukunimeä tarvita. Lauseke tulostaa kaikki käyttäjät kohteesta user_data.
![2023-04-11_10-50](https://user-images.githubusercontent.com/112076418/231093208-1d3d838b-cfd3-4294-a4bd-6d480a814af4.png)

(10) tehtävässä oli sama tavoite, eli saada käyttäjätiedot injektion avulla. Ensin piti selvittää, että kumpaa kenttää voin käyttää injektioon. Kokeilin lisätä kenttiin jotain ja katsoa mitä tapahtuu.

![2023-04-11_11-04](https://user-images.githubusercontent.com/112076418/231096232-50d12e56-46a7-4454-ba34-d23252cd70a9.png)

Login_Count = ? on parametrisoitu lauseke, joten ensimmäistä kenttää ei voi hyödyntää injektiossa. Mutoilin lausekkeen userid kohdan antamaan arvon TOSI, joka sivuuttaa kaiken muun kyselyssä ja tulostaa kaikki tiedot kohteesta `user_data`

```
SELECT * From user_data WHERE Login_Count = 345 and userid= 0 or 1=1;
```
![2023-04-11_11-18](https://user-images.githubusercontent.com/112076418/231099716-983112a8-da6b-4e6b-b3f6-e29bb0a9a170.png)

(11) tehtävässä piti saada injektion avulla tulostettua työntekijöiden data.

![2023-04-11_11-30](https://user-images.githubusercontent.com/112076418/231102820-36cee42c-54fc-4cef-8db8-ce7e9668b84d.png)

Katsomalla lauseketta `"SELECT * FROM employees WHERE last_name = '" + name + "' AND auth_tan = '" + auth_tan + "';` näytti siltä, että molemmat kentät ovat alttiita hyökkäykselle. Kokeilin syöttää injektion Authentication TAN kenttään, joka sulkee lainausmerkeillä kyselyn ja antaa lausekkeelle arvoksi tosi.  

![2023-04-11_11-49](https://user-images.githubusercontent.com/112076418/231107314-150464ce-b382-4170-b802-248196486bf5.png)

Mielenkiinnosta mietin, miten olisin tehnyt tehtävän, jos vain ensimmäinen kenttä olisi ollut altis hyökkäykselle. Kokeilin, pystyisinkö kommentoimaan kokonaan ulos auth_tan vertailun. Syötin employee name kenttään `' or '1' = '1'--`, joka antaa arvoksi TOSI samalla kun `--` sivuuttaa kokonaan auth_tan kentän. Tuloksena sain taas kaikki tiedot!

![2023-04-11_11-54](https://user-images.githubusercontent.com/112076418/231108662-a1b0f4a1-f701-45c7-9e3f-fd81c9d71833.png)

(12) Tehtävässä piti muuttaa injektion avulla Smithin palkkaa. Kokeilin ohjeiden mukaan sulkea ensin nimikyselyn merkeillä `';` ja sitten syöttämällä UPDATE employees SET salary = '13131313' WHERE userid='37648'.

![2023-04-11_12-10](https://user-images.githubusercontent.com/112076418/231113099-a8314ff8-989a-4a1c-b4da-63ceb3806449.png) \
![2023-04-11_12-11](https://user-images.githubusercontent.com/112076418/231113102-29d44fd4-3494-4893-bcfc-32ed8daf586e.png)

Ei toiminut, mutta virheilmoitus viittaa auth_tan kenttään, joten kokeilin tässä tehtävässä samaa mitä tein edellisessä, eli kommentoin auth_tan osion kokonaan ulos edellisessä lausekkeessa käyttämällä `--` lauseen lopussa: 
```
'; UPDATE employees SET salary = '13131313' WHERE userid='37648'--
```
![2023-04-11_12-15](https://user-images.githubusercontent.com/112076418/231114229-318ed303-9fff-488b-8829-df59f6390bb4.png)

Smithin palkka on nyt onnistuneesti suurempi kuin muiden.

(13) tehtävässä oli tarkoitus hävittää access_log, josta selviää mitä kaikkea pahaa on tehty.

![2023-04-11_12-16](https://user-images.githubusercontent.com/112076418/231114698-fc38fc0f-cda3-4346-a9a9-259ea0df3e74.png)

Tämä onnistui samalla logiikalla kuin äskeinen tehtävä. Ensin suljin kyselyn ja sitten syötin käskyn tiputtaa access_log pöydän. Lopuksi kommentoin ulos kaiken muun, joka tulisi käskyn jälkeen.
```
'; DROP TABLE access_log; --
```
![2023-04-11_12-22](https://user-images.githubusercontent.com/112076418/231116248-fb49448e-bff3-4940-bf41-5afb9ecc7f4e.png)

### A2 Broken authentication

**Authentication bypasses: 2 2FA Password Reset**

Tehtävässä oli tarkoitus murtautua käyttäjälle sivuuttamalla kokonaan turvakysymykset. Tehtävän esimerkki kertoo käyttämään proxya ja sitä kautta poistamaan turvakysymykset.

![2023-04-11_12-56](https://user-images.githubusercontent.com/112076418/231125838-ab0c9c97-4d09-4aac-aeab-cbe28a0b8f86.png)

![2023-04-11_12-50](https://user-images.githubusercontent.com/112076418/231125330-487398dd-1552-4e1c-98f3-e56b33a2835d.png)

Avasin ZAP:in ja painoin vihreää pallukkaa pysäyttääkseni tulevan liikenteen.
![2023-04-11_12-53](https://user-images.githubusercontent.com/112076418/231125051-83fc3edf-1374-4427-ae70-7e65bf11c419.png)


Sitten syötin jotain satunnaista kenttiin ja painon Submit

![2023-04-11_12-47](https://user-images.githubusercontent.com/112076418/231123761-81a5dd8c-1bd4-4149-a285-cdba73899fb0.png)

Välittömästi ZAP kaappasi pyynnön. Poistin kysymykset kentästä ja sen jälkeen lähetin sen takaisin painamalla Play nappia.

![2023-04-11_13-06](https://user-images.githubusercontent.com/112076418/231129616-3b34a929-4587-435e-9ccf-f3c70a796de3.png)

![2023-04-11_13-09](https://user-images.githubusercontent.com/112076418/231129302-a45fd314-6309-4921-8a8b-0ada7f564120.png)

Ratkaisu ei ollut oikea.

![2023-04-11_13-16](https://user-images.githubusercontent.com/112076418/231131015-0eb1733d-3c92-43cd-b8de-ee76ef80cafa.png)

Katsoin yläkulmasta vinkkejä ja erityisesti seuraava oli hyödyllinen: 

![2023-04-11_13-17](https://user-images.githubusercontent.com/112076418/231131322-f2d1b08f-7773-4895-9111-255acf4b0ea1.png)

Pysäytin taas ZAP:illa liikenteen ja kokeilin tällä kertaa muokata kysymyksiä poistamisen sijaan.
![2023-04-11_13-19](https://user-images.githubusercontent.com/112076418/231131755-df6540ed-cc83-462b-998f-6e4f4851d416.png)

Onnistui! Parametrien poistaminen ei toiminut, mutta niiden muokkaaminen toimi. Ilmeisesti logiikka on konfiguroitu niin, että sovellus vertailee syötettyjä kysymyksiä tietokantaan, ja koska syötin parametreiksi jotain, mitä ei tietokannasta löytynyt, ei vertailua voinut tapahtua (?). Kunhan parametri sisältää sanan secQuestion ja perään jokin muu numero kuin 1 tai 2, niin hyökkäys toimii.


![2023-04-11_13-19_1](https://user-images.githubusercontent.com/112076418/231131761-8d296b27-f94a-43fb-84bb-1110a17f411d.png)

### A3 Sensitive data exposure
            
**Insecure Login: 2 Let's try**

Tehtävässä piti painaa Log in nappia, josta lähtee eteenpäin pyyntö, joka sisältää toisen käyttäjän kirjautumistiedot. Menin taas ZAP:iin ja painoin vihreää palloa ennenkuin painoin Log in nappia.

![2023-04-11_13-50](https://user-images.githubusercontent.com/112076418/231138832-9e2a2fff-4a24-4c52-93ef-f687fc122935.png)

Log in napinpainalluksen jälkeen ZAP:iin ilmestyi käyttäjänimi ja salasana.

![2023-04-11_13-47](https://user-images.githubusercontent.com/112076418/231139231-46be8aab-6ac1-4518-9eae-ddc564b898c0.png)

Syötin saamani tiedot kenttiin ja sain tehtävän suoritettua.

![2023-04-11_13-55](https://user-images.githubusercontent.com/112076418/231139607-f2e203a8-846e-47e7-b42e-527641b1ab39.png)

Developer toolsin kautta (F12 > Nework > Request) pystyin myös tarkastelemaan POST pyyntöä, kun painoin Log in nappia. Koska liikenne on salaamatonta ja käyttäjätiedot selkokielistä tekstiä, oli tietojen saaminen vaivatonta.

![2023-04-11_13-56](https://user-images.githubusercontent.com/112076418/231140076-fd87fab4-abc3-43b1-9685-9950ac2cc8f5.png)


### A7 Cross Site Scripting (XSS): Cross site scripting

**2 What is XSS?**

![2023-04-11_14-30](https://user-images.githubusercontent.com/112076418/231149096-afb30414-2d38-44e3-9ea7-f2335eda4aac.png)

Tehtävässä pyydettiin syöttämään selaimen hakukenttään `javascript:alert(document.cookie);`. Minulla ei tapahtunut mitään Firefox selaimella, joten kokeilin Chromella.

![2023-04-11_14-35](https://user-images.githubusercontent.com/112076418/231150462-6d3baf25-4af1-438e-86d8-80c44e1bef8d.png)

![2023-04-11_14-36](https://user-images.githubusercontent.com/112076418/231150750-3d526855-3727-44d0-8bf0-6df5db725b85.png)

Nyt toimi ja molemmissa session ID oli sama.

![2023-04-11_14-37](https://user-images.githubusercontent.com/112076418/231150977-45035e63-dd84-4d1b-b792-5387245fc473.png)

**Try It! Reflected XSS**



![2023-04-11_14-47](https://user-images.githubusercontent.com/112076418/231156083-dd44847a-555f-4386-bbac-52f4ff6f04ee.png)

Tehtävässä piti etsiä, mikä kenttä on altis XSS hyökkäykselle. Kokeilin syöttää `<script>alert('test')</script>` pätkän korttitietoihin ja katsoa mitä tapahtuu, kun painan Purchase nappia

![2023-04-11_15-03](https://user-images.githubusercontent.com/112076418/231157059-d2923b14-2500-4e0b-a351-31bfbc90727b.png)


![2023-04-11_15-01_1](https://user-images.githubusercontent.com/112076418/231156646-17ee6eb4-0b66-4bdc-8ff8-d2079e96bf16.png)

Kyseinen kenttä on altis hyökkäyksille!

### A8:2013 Request Forgeries:

**Cross-Site Request Forgeries**

**(3) Basic Get CSRF Exercise**

![2023-04-11_15-08](https://user-images.githubusercontent.com/112076418/231160564-e0dc9a64-4898-4821-bd0f-4e4882e3e971.png)

Tehtävässä oli tarkoitus tehdä pyyntö lomakkeeseen `Submit Query` jostain muualta, kuin sivulta nappia painamalla. Kun painoin nappia sain ilmoituksen

![2023-04-11_15-21](https://user-images.githubusercontent.com/112076418/231160707-b470a680-63c0-4a21-a688-1dba5dca30ec.png)

Tehtävä oli minulle sen verran haastava, että käytin apuna sivulta https://medium.com/@evidencemonday/webgoat-cross-site-request-forgery-solution-1c069985e80f löytyvää ohjetta.

Työpöydälle piti luoda erillinen html tiedosto, joka sisälsi seuraavan HTML koodin:
```
<html>
<body>
 <form action="http://localhost:8081/WebGoat/csrf/basic-get-flag" method="POST">
  <input name="csrf" value="false" type="hidden">
  <input name="submit" type="hidden" value="submit-Query">
  <input type="submit" value="Submit">
 </form>
</body>
</html>
```
Kun avasin tiedoston työpöydältä, niin selaimessa avautui Submit nappi, jota painamalla pyyntö onnistui ja sain talteen uniikin lippunumeron.

![2023-04-11_15-30](https://user-images.githubusercontent.com/112076418/231162852-623ccae7-9d05-4c41-8af2-973ef9c44b5a.png)

![2023-04-11_15-26](https://user-images.githubusercontent.com/112076418/231163094-1b871660-f8d2-4109-ba81-8e3d6f7f2470.png)


![2023-04-11_15-19](https://user-images.githubusercontent.com/112076418/231160571-08629b26-894f-4cb4-81b3-47ffb6d000e2.png)


**(4) Post a review on someone else’s behalf**

Tehtävässä oli tarkoitus kirjoittaa arvostelu payloadin avulla.

![kuva](https://user-images.githubusercontent.com/112076418/231168230-67d5e404-681c-4465-a55d-da0741e6c192.png)

Arvostelun kirjoittaminen suoraan lomakkeen kautta ei tässä tehtävässä toiminut.

![2023-04-11_15-51](https://user-images.githubusercontent.com/112076418/231168342-b9e902a9-c1bf-48a8-ab73-8196549c7897.png)


Tässä tehtävässä käytin samaa [ohjetta](https://medium.com/@evidencemonday/webgoat-cross-site-request-forgery-solution-1c069985e80f) kuin edellisessä tehtävässä. Minun piti taas tehdä työpöydälle tiedosto ja avata se. Tiedostoon laitoin seuraavan koodin:
```
<html>
<body>
 <form action="http://localhost:8081/WebGoat/csrf/review" method="POST">
  <input name="reviewText" value="ihan baska" type="hidden">
  <input name="stars" type="hidden" value="1">
  <input name="validateReq" type="hidden" value="2aa14227b9a13d0bede0388a7fba9aa9">
  <input type="submit" value="Submit">
 </form>
</body>
</html>
```
Kun painoin Submit, sain ilmoituksen ja viestin, että sain jätettyä arvostelun muokatuilla tiedoilla.

![2023-04-11_15-52](https://user-images.githubusercontent.com/112076418/231168426-04fe09e2-610e-4498-9119-075a906982bd.png)




![2023-04-11_15-43](https://user-images.githubusercontent.com/112076418/231167260-52d6b467-eac2-4c40-b9d9-e5b062c9a12d.png)
