### Sieppaa ja analysoi verkkoliikennettä

Käytin tässä tehtävässä Kali Linux käyttöjärjestelmää, joka sisältää paljon työkaluja valmiiksi asennettuna.

Aloitin sieppaamalla omaa verkkoliikennettä wiresharkilla. Komentoriville syötin komennon `wireshark`, joka käynnistää Network Analyzer ohjelman.

![2023-03-27_09-55](https://user-images.githubusercontent.com/112076418/227863449-79bc71ec-bcbc-4cff-9a1d-2d899b480cbe.png)

Valitsin siepattavaksi eth0 interfacen tuplaklikkaamalla.

![2023-03-27_09-56](https://user-images.githubusercontent.com/112076418/227863751-6e6e74b9-7b67-4d13-a241-6887e7383e21.png)

Tuplaklikkauksen jälkeen näkymä näytti tältä: 

![123](https://user-images.githubusercontent.com/112076418/227870296-81224cfd-459a-46a0-96b7-90f12a29579a.png)

Wireshark antaa paljon tietoja paketteihin liittyen, kuten IP osoitteet ja porttien numerot liikenteen välillä.

Kun avasin sivun google.com, wireshark tulosti tiedot kyseisestä liikenteestä. Filtteröin tulokset syöttämällä "Apply a display filter" kohtaan DNS. DNS filtterin avulla sain selville palvelimen osoitteen nimen. 

![2023-03-27_11-04](https://user-images.githubusercontent.com/112076418/227879385-4a1fdecd-61b0-4a89-99af-2ea0ab135af2.png)

