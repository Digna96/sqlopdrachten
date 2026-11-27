# Sql basis

### Database 
Maak gebruik van het sql-bestand reisbureau.sql en voer hierop onderstaande opdrachten uit.
Theorie kun je vinden op: https://www.edutorial.nl/dbq/introductie/

### Queries reisbureau
* Geef de namen van de klanten die in Rotterdam wonen
SELECT naam FROM `klanten` WHERE Plaats = 'rotterdam'

* Geef de namen van de klanten die geen reis geboekt hebben.
SELECT klanten.naam
FROM klanten
LEFT JOIN boekingen
ON klanten.Klantnummer = boekingen.Klantnummer
WHERE boekingen.Klantnummer IS NULL;

* Hoeveel klanten komen er niet uit Rotterdam
SELECT Naam FROM `klanten` WHERE Plaats != 'rotterdam' GROUP BY Naam

* Hoeveel reizen hebben als bestemming Afrika?
SELECT Werelddeel, COUNT(*) AS aantal
FROM bestemmingen
WHERE Werelddeel = 'Afrika'
GROUP BY Werelddeel;


* Hoeveel moeten de klanten, die naar Azië gaan, in totaal betalen?
SELECT SUM(reizen.`Prijs per persoon`) AS totaalbedrag
FROM bestemmingen
JOIN reizen
ON bestemmingen.Bestemmingcode = reizen.Bestemmingcode
WHERE bestemmingen.Werelddeel = 'Azie';

antwoord is 28881


* Geef de namen van de klanten die met kinderen op reis gaan.
SELECT Naam FROM boekingen
JOIN klanten
ON boekingen.Klantnummer = klanten.Klantnummer
WHERE boekingen.`Aantal kinderen` > 0;

* Hoeveel verschillende reizen kun je boeken bij dit reisbureau?
SELECT COUNT(*) AS aantal_bestemmingen
FROM bestemmingen;

* Geef de naam en postcode van de klanten die in een postcode gebied wonen dat begint met een 9.

SELECT naam, postcode
FROM klanten
WHERE postcode LIKE '9%';

* Groepeer de klanten op woonplaats. Geef de woonplaats en het aantal klanten per woonplaats.
SELECT Plaats, COUNT(*) AS aantal_klanten
FROM klanten
GROUP BY Plaats;

* Geef naam en datum van de klanten die voor de maand April een reis hebbben geboekt.
SELECT naam FROM klanten
JOIN boekingen
ON klanten.Klantnummer = boekingen.Klantnummer
WHERE MONTH(boekingen.Boekdatum) = 4;

* Geef de namen van klanten, het werelddeel van de bestemming en het aantal dagen van de reis voor boekingen van minimaal 15 dagen.
SELECT klanten.Naam, bestemmingen.werelddeel, reizen.`aantal dagen`
FROM klanten
JOIN boekingen
ON klanten.Klantnummer = boekingen.Klantnummer
JOIN reizen
ON reizen.Reisnummer = boekingen.Reisnummer
JOIN bestemmingen
ON reizen.Bestemmingcode = bestemmingen.Bestemmingcode
WHERE reizen.`aantal dagen` >= 15;
