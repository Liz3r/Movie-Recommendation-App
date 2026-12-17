#Pokretanje i korišćenje aplikacije:

	#1 	Docker
		Aplikacija se može pokrenuti iz docker-a komandom: docker compose up --build
		iz root direktorijuma
	#2  Manualno
	- instalirati npm zavisnosti (node modules) komadnom: nmp install
	- pokrenuti neo4j komandom 'neo4j console' iz bin direktorijuma neo4j-a 
	- pokrenuti express iz početnog direktorijuma aplikacije komandom: npm run server
	- pokrenuti react aplikaciju iz početnog direktorijuma aplikacije komandom: npm start
    
		filmovi se mogu dodati u json formatu (kopirati iz fajla moviesCollection.json koji se nalazi u pocetnom direktorijumu) klikom na dugme 'add movies'
		ili pokretanjem query-ja iz fajla addMoviesQuery.txt u neo4j browseru

#Opis
	Aplikacija demonstrira praktičnu upotrebu graph baze podataka NEO4J
	Korisnik nakon registracije i logovanja (autentifikacija obezbedjena pomoću JWT) ima mogućnost
	pretrage filmova po imenu, režiseru ili glumcima kao i prikaz detalja, ostavljanje ocene i
	preporukama sličnih korisnika.
	
	Vizuelni prikaz korespondira sa strukturom same baze tako da prikaz uvek pokazuje pogled
	na ostatak baze iz perspektive trenutno izabranog čvora (kroz veze koje taj čvor ima sa drugim čvorovima)
	Selektovani film pokazuje, pored statičnih svojstava, glumce i režisere koji su povezani sa čvorom filma.
	Selektovanjem nekog od glumaca ili režisera prikazuju se filmovi u kojima glumi taj glumac ili koji je
	režirao taj režiser... 
	Na taj način se kroz korisničku interakciju putuje od jednog do drugog čvora kroz graf baze podataka.
	Deo baze koji ostaje skriven od korisnika na ovom putu je interakcija drugih korisnika (njihove ocene filmova).
	
	Suštinska funkcija i use-case graf baze podataka u ovom kontekstu je preporuka filmova:
		Preporuka filmova se dobija tako što se pronalaze korisnici koji su imali slične ocene
		kao i korisnik koji traži preporuku, rangiraju se po sličnosti interakcija, a onda
		se, kao rezultat, dobijaju filmovi koje su takvi korisnici visoko ocenili.
	
#Prikaz 
	<img src="docs/images/Screenshot_8.png" width="600" />
	<img src="docs/images/Screenshot_3.png" width="600" />
	<img src="docs/images/Screenshot_5.png" width="600" />