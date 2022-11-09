Hallo, in dit wiki document ga ik vertellen hoe ik mijn website toegankelijk en responsive heb gemaakt. Ik bouw verder op de website van sprint drie. Ik heb een lighthouse test uitgevoerd en dit was het resultaat:

![image](https://user-images.githubusercontent.com/60781257/200780364-5275b32c-47e8-4cc3-afdf-cb88e5b15a2c.png)

Hoe heb ik dit gedaan, en hoe is het gegaan? Dat ga ik uitleggen. Het begon bij het analyseren.

## Analyseren:
Uit de test krijg je een aantal feedback punten. Sommige feedback is een beetje vaag. Van tevoren heb ik een [WCAG Audit](https://github.com/Knetters/all-human-wcag-audit/wiki/Accessibility-report) gedaan op een andere website dus ik was al een beetje bekend met het proces.

Milan en ik wisten al een beetje waar de problemen eventueel zouden kunnen liggen dus het was niet gek om te zien dat er namen ontbraken bij buttons. Dit zijn best wel belangrijke elementen waar we er veel van hebben dus het was noodzakelijk om daar iets mee te doen.

Milan en ik hebben niet alleen de website meer toegankelijk gemaakt, we hebben ook een responsive ontwerp gemaakt voor de desktop weergave. Dit was ook een userstory. We zijn begonnen met nadenken. Wat moet er precies veranderen van de mobiele versie om het functioneel te maken op je desktop. Je moet meer met knoppen doen en je kan minder swipen met je vinders. Je wil hover effecten hebben die je niet zou kunnen zien op je telefoon. Er is dus veel wat anders aangepakt moet worden. Het was ook een doel van mij om de data uit het json bestand te implementeren in de website.

## Ontwerpen
Hoe maak je van een mobiel versie een desktop versie. Ik ben meteen gaan schetsen. De belangrijkste dingen die we wilde hebben was een kaart en een lijst met data er in. Dit was mijn eerste schets;

![image](https://user-images.githubusercontent.com/60781257/200784408-bcf48600-c730-4da6-be06-2e4ed69de18c.png)

Dit was al een goeie basis om te beginnen. De zelfde dag ben ik gaan bouwen maar het heeft niet lang geduurd voordat ik weer in de ontwerp fase zat. Wat gebeurt er wanneer een gebruiker op een element in de lijkt klikt? Dit was de oplossing:

![image](https://user-images.githubusercontent.com/60781257/200785288-32cb0f0b-636a-48eb-b3fc-9e0e4eefa2d3.png)

Nu konden we echt gaan bouwen.

## Bouwen
De dag na het ontwerpen was een dag dat Milan en ik allebei thuis waren. Dit betekende niet dat we stil gezeten hebben. Het is mij gelukt om uit een json bestand de data te halen. Dit is mij gelukt met `fetch("https://knetters.github.io/coding-the-curbs/scripts/smartzones.json")`. Ik link naar de url van GitHub want anders werkt het niet op Github Pages. 

Door middel van een forEach loop heb ik de data onder elkaar gekregen. Dit zit in de forEach loop:

![image](https://user-images.githubusercontent.com/60781257/200786769-35f9fb11-e6b3-40f9-8924-d00be991efb9.png)

Het was de eerste keer voor mij dat ik data uit een json bestand opnam en ik was ook heel blij dat het uiteindelijk gelukt is. 

Ik heb met de zelfde logica ook een info tabje gemaakt waar de informatie van het geselecteerde item terecht komt. Het mooie is dat ik dit met heel weinig tot bijna geen google heb gedaan en werkend gekregen. Wanneer een item uit de lijst wordt geselecteerd krijgt hij een Id mee. Met de regel `if (smartzone.smartzoneId == Id)` heb ik een blok kunnen vullen met data die alleen de gebruiker wil zien.

Wanneer de gebruiker op een nieuw item klikt verdwijnt het huidige item en wordt het vervangen door het nieuwe item uit het json bestand.

Dit is het eindresultaat geworden:

![image](https://user-images.githubusercontent.com/60781257/200790937-0bceee8b-7ac5-4b58-92d7-07400118bfb9.png)

Terugkomend op het toegang baar maken van de website. Er waren een hoop knoppen en fouten in de hiërarchie, er ontbraken alt tags en het contrast was niet optimaal. Dit hebben we allemaal snel opgelost en nu hebben we een score van 97! Waarom niet 100? We hebben gekozen voor donkergrijze tekst als kleine labels. Omdat het geen AAA keuring heeft krijgen we minpunten. Ik vind het lastig om hier iets mee te doen want het was een ontwerpkeuze.

## Intergreren
Zoals gewoonlijk staat alles op GitHub. Met behulp van GitHub pages kan je de website openbaar maken. Milan en ik kunnen ons werk ook combineren en samenvoegen doormiddel van GitHub desktop. Dit scheelt tijd en werk en is enorm handig. De versie beheer is ook van pas gekomen. Ik heb samen met Milan de website een keer helemaal kapot gemaakt. Gelukkig worden alle versies bewaard en kan je makkelijk terug naar een oude versie waar alles het nog gewoon doet.

## Testen
We hebben natuurlijk verschillende testen uitgevoerd om de toegankelijkheid op te krikken. Ook hebben we veel op andere browsers en schermen de desktop versie getest. Het font was anders op verschillende browsers. We hebben heel lang zitten kijken waar dat aan lag en we hadden het bijna opgegeven. Achteraf bleek het zo te zijn dat mijn browser was ingezoomd naar 80% voor de localhost webpagina. Snelle fix dus.