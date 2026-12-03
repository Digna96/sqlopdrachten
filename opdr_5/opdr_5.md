# Sql basis

### Database
Maak gebruik van het sql-bestand flits.sql en voer hierop onderstaande opdrachten uit.
Theorie kun je vinden op: https://www.edutorial.nl/dbq/introductie/

### Queries flitspaal
* Welke cameras zijn er en waar staan ze (id, address, city, max_speed).

SELECT id, address, city, `max_speed` FROM `cameras` WHERE 1

* Overzicht van boetes op 50km wegen
SELECT * FROM `fines` WHERE `speed_limit`=50

* Overzicht van overtredingen van 1 kenteken.
SELECT license, COUNT(license) AS aantal
FROM `flashes` 
GROUP BY license 
HAVING COUNT(license) > 1;

* N.a.w.-gegevens van de hardrijders die het meest in de fout zijn gegaan. (top 10)
SELECT first_name, address, city
FROM licenses
JOIN fines
ON licenses.id = fines.id
GROUP BY first_name, address, city
ORDER BY COUNT(fines.id) DESC
LIMIT 10;


* Welke camera’s (id, address, city) meten de meeste snelheidsovertredingen (top 10)

SELECT cameras.id, address, city
FROM cameras
JOIN fines
ON cameras.id = fines.id
GROUP BY id, address, city
ORDER BY COUNT(fines.id) DESC
LIMIT 10;




* Welke auto’s (kenteken, merk, type) zijn het meeste geflitst
Merk en type staan nergens in de database

* Welke flitspaal (=camera met id, address, city) flitst het meest (top 10)
SELECT flashes.id, address, city
FROM cameras
JOIN flashes
ON cameras.id = flashes.id
GROUP BY id, address, city
ORDER BY COUNT(flashes.id) DESC
LIMIT 10;




* Kentekens van auto’s die het hoogste bedrag aan boetes hebben gekregen (top 10)

SELECT licenses.id, address, city, fines.fine
FROM licenses
JOIN fines
ON licenses.id = fines.id
GROUP BY id, address, city
ORDER BY SUM(fines.fine) DESC
LIMIT 10;


* Overzicht van auto’s (kenteken, merk, type) waarvan het kenteken overeenkomt met sitecode 10 (zoals X-999-XX) https://nl.wikipedia.org/wiki/Nederlands_kenteken.
