# Sql basis

### Database gegevens aanpassen
Maak gebruik van het sql-bestand idscan.sql en voer hierop onderstaande opdrachten uit.
Theorie kun je vinden op: https://www.edutorial.nl/dbq/introductie/

### Queries winkelketen
* Welke medewerkers (id, voornaam, achternaam)zijn er in dienst van de winkelketen.
SELECT id, firstname, lastname FROM persons

* Hoeveel medewerkers hebben dezelfde functie (jobtitle)
SELECT jobtitle, COUNT(*) AS aantal_medewerkers
FROM persons
GROUP BY jobtitle;

* Hoeveel medewerkers zijn professor of ingenieur (title = prof, ir of ing)
SELECT firstname, title
FROM persons
WHERE title IN ('prof.', 'ir.', 'ing.');

* Overzicht van medewerkers (id, voornaam, tussenvoegsel, achternaam) per gebouw (buildingname, street en buildingnumber)

SELECT persons.id, firstname, lastname,
       buildingname, street, buildingnumber
FROM persons
JOIN buildings
ON persons.id = buildings.id;

* Overzicht van medewerkers (id, voornaam, tussenvoegsel, achternaam) die op een *  * bepaalde datum in gebouw met id 1 waren (buildingname, 

SELECT persons.id, firstname, lastname, buildingname, scandate
FROM persons
JOIN scans
ON persons.id = scans.person_id
JOIN buildings
ON scans.building_id = buildings.id
WHERE buildings.id = 1
AND scans.scandate = '2023-10-03';

* Overzicht van medewerkers die op diezelfde datum vergeten zijn om uit te checken

SELECT DISTINCT persons.id, firstname, lastname
FROM persons
JOIN scans
ON persons.id = scans.person_id
WHERE scans.scandate = '2023-10-03'
AND scans.in_out = 'in'
AND scans.building_id = 1
AND NOT EXISTS (
    SELECT *
    FROM scans AS s2
    WHERE s2.person_id = scans.person_id
    AND s2.building_id = scans.building_id
    AND s2.scandate = scans.scandate
    AND s2.in_out = 'out'
    AND s2.scantime > scans.scantime
);

* Overzicht van het aantal medewerker per gebouw op 13 september 2023.
SELECT buildings.buildingname, COUNT(DISTINCT scans.person_id) AS aantal_medewerkers
FROM scans
JOIN buildings
ON scans.building_id = buildings.id
WHERE scans.scandate = '2023-09-13'
AND scans.in_out = 'in'
GROUP BY buildings.buildingname;

* Overzicht van medewerkers en het aantal uur dat ze op 15 september 2023 hebben gewerkt.
SELECT persons.id, firstname, lastname,
TIMESTAMPDIFF(HOUR, scans.scantime, s2.scantime) AS gewerkte_uren
FROM persons
JOIN scans
ON persons.id = scans.person_id
JOIN scans AS s2
ON persons.id = s2.person_id
WHERE scans.scandate = '2023-09-15'
AND scans.in_out = 'in'
AND s2.scandate = '2023-09-15'
AND s2.in_out = 'out';

* Medewerker van de maand! (De medewerker die het meeste uren heeft gemaakt van iedereen in de maand september)
SELECT persons.id, firstname, lastname,
SUM(TIMESTAMPDIFF(MINUTE, s_in.scantime, s_out.scantime)) / 60 AS totaal_uren

FROM persons

JOIN scans AS s_in
ON persons.id = s_in.person_id

JOIN scans AS s_out
ON persons.id = s_out.person_id

WHERE s_in.scandate = s_out.scandate
AND s_in.scandate >= '2023-09-01'
AND s_in.scandate < '2023-10-01'
AND s_in.in_out = 'in'
AND s_out.in_out = 'out'
AND s_out.scantime > s_in.scantime

GROUP BY persons.id, firstname, lastname
ORDER BY totaal_uren DESC
LIMIT 1;