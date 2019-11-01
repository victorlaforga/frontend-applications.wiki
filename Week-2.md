# Week 2
## Maandag
Na de herfstvakantie was het weer tijd om aan de slag te gaan. Op maandag ben ik aan de slag gegaan met state en props. Dit was nog iets wat nog niet heel duidelijk was voor mij. Ik kreeg de data in mijn console door mijn query te fetchen, maar niet in mijn applicatie. Dit is me vandaag wel gelukt en hiermee kan ik dus verder bouwen. Ik heb state en props redelijk onder de knie gekregen. Waar ik nu een beetje tegen aan loop is het filteren van de data in de queries, dit is een challenge die ik hopelijk morgen kan oplossen.

![](https://user-images.githubusercontent.com/37700441/68030172-23b93380-fcb9-11e9-8788-40710cf8fdb7.png)

```
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>

SELECT ?cho ?place ?placeRegio ?placeRegioName ?title ?pic WHERE {
?cho edm:isRelatedTo <https://hdl.handle.net/20.500.11840/termmaster2706> .
?cho dct:spatial ?place .
?cho dc:title ?title .
?cho edm:isShownBy ?pic .
?place skos:broader ?placeRegio .
?placeRegio skos:prefLabel ?placeRegioName .
} LIMIT 200
```

## Dinsdag
Deze dag ben ik thuis gebleven omdat ik de nacht van maandag op dinsdag gewerkt heb (nachtdienst). Hierdoor was het voor mij lastig om de dag door te trekken zonder slaap & rust. Ik ben deze dag een beetje gaan vormgeven en aan mijn applicatie (simpele CSS en HTML), ik heb me minder gefocust op de javascript omdat ik weinig tijd had. Morgen wil ik gaan werken aan de verschillende queries en het genereren van de random kledingstukken.

## Woensdag
Waar ik gister was gebleven, ben ik vandaag mee door gegaan. Dit was een erg nuttige dag voor mezelf. Ik heb verschillende queries gemaakt per verschillend kledingonderdeel (schoeisel, kleding voor boven de romp, hoofdbedekking etc. Ik heb ook gezorgd dat er bij het refreshen van de pagina, en random object/kledingstuk per kledingsoort wordt geladen. Dit wil ik nu omzetten in een button, dus als er op een knop wordt geklikt dat er dan een random outfit wordt samengesteld. Maar ook per kledingstuk een knop zodat je per kledingstuk kan kiezen om een nieuw object te genereren. Als de gebruiker bijvoorbeeld blij is met het schoeisel en de hoofdbedekking, maar niet met de broek? Dan kan de gebruiker kiezen om alleen de broek te veranderen bij het outfit, en hieruit vervolgens geïnspireerd raken voor een nieuw design door een bepaalde combinatie.

## Donderdag
![](https://user-images.githubusercontent.com/37700441/67942928-3fe5a380-fbd9-11e9-9b74-131a31d84a5b.png)

Op donderdag heb ik zo goed als mijn applicatie afgerond, ik heb het voor elkaar gekregen om voor elk kledingstuk een vernieuw knop te plaatsen die ervoor zorgt dat er een nieuw kledingstuk wordt gegenereerd (als de gebruiker niet blij is met de combinatie). Verder heb ik vandaag nog aan de CSS gewerkt om het mooi onder elkaar te krijgen.

![](https://user-images.githubusercontent.com/37700441/68029841-61698c80-fcb8-11e9-90f1-16fb413967ba.png)

## Vrijdag
Beoordeling & concept presentatie.

### Discussie Frameworks
Het was goed om de ervaringen en kennis van andere aan te horen. Wat vooral opviel is dat de minst bekende frameworks vaak wel als het onduidelijkst en 'slechts' werden ervaren. Dit kan natuurlijk door de documentatie komen of andere factoren. Een bijzonder punt van discussie die niet echt is gevoerd is was het laatste punt over de inkomsten van de eigenaren van de frameworks. Deze bestaan vaak uit donaties of bedrijven die geld er in pompen. Als ik mezelf zou moeten verplaatsen in de eigenaren van de frameworks had ik het anders aangepakt. Dit kan doormiddel van een soort van een maandelijks abonnement voor een lage prijs. Ik had er iig wel geld voor gevraagd, helemaal als ik er veel tijd in zou insteken.