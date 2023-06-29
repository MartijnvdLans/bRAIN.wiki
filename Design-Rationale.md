# Design Rationale Team Daniël, Martijn en Brent

## Probleemdefinitie
Het bedrijf SPATwater richt zich op klimaatadaptatie en wil een applicatie ontwikkelen waarmee bewoners de regenopvang in hun regentonnen kunnen beheren. Het doel is om meer regenwater op te vangen, zodat het niet in het riool terechtkomt, maar in de grond kan infiltreren en zo bijdraagt aan het verminderen van waterverspilling. Het huidige probleem is dat veel regenwater verloren gaat doordat het rechtstreeks in het riool stroomt en uiteindelijk in zee belandt, waar het onbruikbaar wordt vanwege het zoutgehalte.

SPATwater heeft de taak aan ons gegeven om een applicatie te ontwikkelen die bewoners helpt bij het beheren van hun regenopvang in de regenton. De applicatie moet bewoners in staat stellen om het opgevangen regenwater te monitoren, meldingen te ontvangen wanneer de regenton geleegd moet worden en gebruik te maken van weersvoorspellingen om te anticiperen op komende regenbuien. Het uiteindelijke doel is om waterverspilling te verminderen door het efficiënt gebruik van regenwater en bij te dragen aan een verbeterd milieu.

Het project brengt enkele uitdagingen met zich mee, zoals het bepalen van de nauwkeurigheid van de hoeveelheid water in de regenton vanwege verdamping en mogelijke variaties in de aansluiting van regenpijpen op regentonnen. Daarnaast is het cruciaal om de applicatie gebruiksvriendelijk en visueel aantrekkelijk te maken, zodat bewoners de app graag willen gebruiken. Het eindresultaat van het project zal klimaatbewuste gebruikers aantrekken die zich bezighouden met waterbesparing en bijdragen aan een verbeterd milieu.

Het belangrijkste doel van de applicatie is het voorkomen van waterverspilling door het gebruik van regentonnen. De applicatie moet tijdige meldingen sturen wanneer de regenton vol dreigt te raken, gebaseerd op weersvoorspellingen. Daarnaast moeten gebruikers in staat zijn om de opgeslagen hoeveelheid regenwater te monitoren en te beheren. Het prototype van de applicatie moet indrukwekkend zijn en de gebruikers overtuigen van de waarde van het idee.

## Onze oplossing
De applicatie die wij hebben gebouwd zorgt ervoor dat gebruikers kunnen controleren hoeveel water er in hun regenton zit en wanneer deze vol wordt geschat. Gebruikers die voor het eerst op de app komen die worden een paar vragen gesteld om een berekening te kunnen maken. Belangrijk voor ons concept waren de oppervlakte van het dak, het aantal regentonnen en het aantal regenpijpen.

<img src="https://github.com/Davi9898/bRAIN/assets/74150653/761219cd-cc97-4ae5-99d9-24447109a9a1" WIDTH= "600px">

Zodra alle gegevens zijn ingevoerd komt de gebruiker op de homepagina terecht waar hun regenton staat. Voor ons concept hebben we gekozen om 1 regenton te doen. Hier kan de gebruiker inzicht hebben in hoe vol hun ton is en hebben zij de mogenlijkheid om hun ton te legen. Tijdens het legen ziet de gebruiker een leuke animatie en als de ton te vol raakt wordt het gras geel, wat de gebruiker motiveerd om de ton te legen.

<img src="https://github.com/Davi9898/bRAIN/assets/74150653/63393d08-cda4-4a8f-ae2f-80a2897e9bf3" WIDTH= "200px">
<img src="https://github.com/Davi9898/bRAIN/assets/74150653/cdcebef0-3c5c-40e6-9527-83b6a8d3bc1b" WIDTH= "200px">
<img src="https://github.com/Davi9898/bRAIN/assets/74150653/7f8a59d4-a89f-4acf-8992-fe7c2242f42a" WIDTH= "200px">



Als de gebruiker er achter komt dat er gegevens fout staan, dan kunnen ze deze nog aanpassen bij settings. Daarnast kunnen ze bij statistieken inzien wanneer de volgende bui is, wanneer de ton vol geschat wordt en hoeveel liter water ze in totaal al bespaard hebben.

<img src="https://github.com/Davi9898/bRAIN/assets/74150653/7796ec15-6111-47de-a591-b6ab6a3035f5" WIDTH= "200px">
<img src="https://github.com/Davi9898/bRAIN/assets/74150653/9bb308f0-5f18-4d58-aa8c-ab2886ad1211" WIDTH= "200px">

## Onboarding
We hebben een onboarding toegevoegd aan de app, zodat mensen die de app voor het eerst gebruiken zich comfortabel voelen en weten hoe ze alles kunnen gebruiken. De onboarding helpt gebruikers stap voor stap bij het leren van de belangrijkste dingen in de app. We stellen in de onboarding ook een aantal vragen aan de gebruikers, zoals wat voor soort dak ze hebben (punt, schuin, plat), hoe groot het dak van de gebruiker is in m2, hoeveel regenpijpen ze in bezit hebben die aangesloten zijn tot de regentonnen en tot slot hoeveel regentonnen ze in bezit hebben. 

We hebben eerst het onboarding proces geschetst op Figma. Dit is hoe het eruit kwam te zien:

<img src="https://github.com/Davi9898/RainTon/assets/94917751/1782c306-1246-4d9e-90d4-c3b36f64f68f" WIDTH= "200px">
<img src="https://github.com/Davi9898/RainTon/assets/94917751/ffb1fe97-6135-4759-9741-dd45a19b3ccb" WIDTH= "200px">
<img src="https://github.com/Davi9898/RainTon/assets/94917751/97b677f2-2966-412b-ba2b-62dd2f1a9d65" WIDTH= "200px">
<img src="https://github.com/Davi9898/RainTon/assets/94917751/214df662-c0d2-491b-800c-69a45dea5023" WIDTH= "200px">
<img src="https://github.com/Davi9898/RainTon/assets/94917751/f6a9d3ee-4da2-417f-85fe-a73f5c0589da" WIDTH= "200px">
<img src="https://github.com/Davi9898/RainTon/assets/94917751/000a58e6-6526-4f60-991e-fe6831a4f5ed" WIDTH= "200px">

Daarna zijn we de onboarding gaan bouwen in code. Hiervoor hebben we HTML, CSS en JavaScript gebruikt. 

## Regen animatie
We wilden ook nog een regen animatie toevoegen aan onze app. Dit hebben we gedaan voornamelijk om de app aangenamer te maken voor de gebruiker.