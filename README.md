# Learning log

## 10-12-2026

Vandaag ben ik mijn website weer verder gaan verbeteren. Ik ben begonnen met het maken van een simpele skiplink, deze is verstopt normaalgesproken totdat je in screenreader modus gaat. Als je deze inklikt met het toetsenbord dan springt de pagina direct naar de main content. Vervolgens ben ik de titels boven de filmrollen gaan stylen, ik heb besloten dit in dezelfde kleur te doen als de filmrol doosjes bovenin zodat het duidelijk is welke bij welke hoort.

![Filmrol Titels gestyled](images/huiswerk/FilmRolTitels.png)

Vervolgens heb ik alle max-widths aangepast naar min-widthst zoals we het moeten doen.

Ik had aan het einde van de vorige sprint feedback gekregen van Barbara dat ik misschien iets kan doen dat als ik klik op de foto's er iets van mijn alt tekst in beeld komt. Maar ik had ook van Vasilis gehoord dat ik iets minder eigen dingen en technieken moet toevoegen en vooral alleen de dingen uit de deepdives. Hierdoor heb ik in de les van woensdag met Barbara afgesproken dat ik nog even wacht met het maken van dat onderdeel totdat we er misschien wat meer uitleg over krijgen in de lessen.

Voor de rest heb ik een privacyverklaring toegevoegd aan mijn formulier en heb ik volgensmij alle toegankelijke elementen toegevoegd. Mijn checklist van aanpassingen heb ik ook afgerond.

## 8-12-2026

Vandaag heb ik al veel van de verbeterpunten toegepast op mijn pagina. Ik heb mijn focusstate aangepast, light en dark mode groter gemaakt, alts toegevoegd aan elke foto, de kleur van tekst selecteren aangepast, mijn form onderaan het scherm gestyled op basis van de rest met een passende contact knop bovenaan en het lang atribuut toegevoegd bij engelse woorden.
![grotere light en dark mode knoppen en contact knop](images/huiswerk/viewfinderNew.png)
![Nieuw formulier gestyled](images/huiswerk/FormulierNew.png)

## 7-12-2026

Samen met Plamedie hebben we elkaars website getest en bekeken op toegankelijkheid. Als eerste hebben we de screenreader gebruikt, dit werkte bij ons beide goed. Ook het contrast op beide websites is goed. Als laatste keken we naar navigatie met het toetsenbord, dit werkte bij plamedie al perfect en bij mij werkte het wel ik moet alleen mijn focus states beter maken omdat het een beetje lastig te zien is.

Ook hebben we samen de WCAG checklist doorlopen. Hieruit haal ik een aantal verbeterpunten:

1. Ik moet bij sommige engelse woorden het lang attribuut toepassen.
2. Mijn focus state is niet zichtbaar genoeg.
3. Light en dark mode buttons groter.
4. Alts toevoegen aan elke foto.
5. Skip link toevoegen.
6. Custom selectie kleur toevoegen.

Daarnaast heb ik zelf nog dingen die ik wil aanpassen:

1. form onderaan de pagina met knop bovenin.
2. Titels van landen stylen.

## 6-12-2026

Vandaag ben ik aan de slag gegaan met een redesign van mijn header, zoals ik gehoord had in het feedback. Ik ben mijn echte camera erbij gaan pakken om te kijken of er iets is dat ik kan toevoegen aan mijn website. Toen kwam ik op het idee om de zoeker te maken als header. Deze heeft unieke details die wel iets kunnen toevoegen aan het ontwerp.
Toen ben ik in HTML en CSS aan de slag gegaan om dit te maken. Eigenlijk lukte alles al best snel, ik zat alleen een beetje vast met hoe ik de lijntjes in de hoekjes ga doen. Ik had wel al bedacht dat dit met gradients kon netzoals mijn filmrol maar wist nog niet helemaal goed hoe ik dit zou doen. Ik heb dus met behulp van ChatGPT de hoekjes gemaakt en heb het ook laten uitleggen zodat ik het begrijp.

In mijn feedback van Barabara moest ik ook nog even kijken naar de fonts, ik heb besloten om 3 fonts te gebruiken, Stint ultra voor de filmrolletjes, Georgia voor de titels omdat ze een old school maar elegante uitstraling hebben en Courier New voor de kleinere teksten omdat dit een beetje het technische lettertype na bootst van een camera.

De zoeker heeft ook een dark mode.

![Nieuw ontwerp header](images/huiswerk/HeaderNew.png)

## 4-12-2026

Vandaag heb ik in de les met Barbara en Vasilis gesproken over mijn voortgang, ik heb van Barbara handig feedback gekgren over mijn design en hoe ik het kan verbeteren. Vasilis heeft mij tips gegeven over mijn css en html en heeft mij geholpen met het oplossen van een probleempje dat ik had.

## 3-12-2026

Vandaag heb ik het practica over grids gedaan. Dit vond ik erg handig omdat ik de Area grids veel makkelijker vind in te delen dan individueel per element de positie in de grid neer te zetten.

Ook heb ik mijn website beter laten werken op de mobiele versie, zoals hieronder te zien is schaalde de website nog niet helemaal goed naar een kleiner scherm:
![Voor mobiele aanpassingen](images/huiswerk/BeforeMobile.PNG)

Vervolgens heb ik voor mijn kolommen minmax() gebruikt omdat ik dit zag langskomen in het practica vandaag, dit zorgt ervoor dat de kolommen ook kleiner mogen worden dan de content erin. Toen had ik het probleem dat mijn teksten van de reis rolletjes uitstaken, dit heb ik opgelost met een clamp() functie, hiermee kan je de tekst schalen aan de hand van de grootte van het scherm. Zie nieuwe versie hieronder.

![Na mobiele aanpassingen](images/huiswerk/AfterMobile.PNG)

## 2-12-2026

Vandaag in de les hebben we gekeken naar toegankelijkheid van websites. We hebben dark patterns onderzocht, screenreaders gebruikt en we moesten een spiekbrief maken van de shortcuts voor de reader.

![Spiekbriedje voor screenreader](images/huiswerk/SpiekbriefReader.JPG)

### checkout

1. Een wireflow is een combinatie van een flowchart en een wirerame, dit zorgt ervoor dat je de stappen van een bepaalde taak op een website kan zien maar echt op een visuele manier in de vorm van een schets van de pagina's.

2. Dark UX patterns zijn bepaalde elementen op een website die je proberen te verleiden of overhalen om iets te doen. Bijvoorbeeld fake urgency waar een timer bij staat om bijvoorbeeld korting te krijgen. Fake scarcity geven ze aan dat een product bijna op is ookal is dat niet zo. confirmshaming waar je mensen slecht laat voelen als ze iets annuleren.

## 1-12-2026

Vandaag heb ik een formulier op mijn pagina gemaakt volgens het practicum, ik wist al een beetje hoe dit moest omdat ik ook een form had gemaakt voor mijn light en dark mode. Nu begrijp ik het nog beter en weet ik ook hoe ik het kan stylen. Ik wist bijvoorbeeld ook niet dat je valid en invalid states makkelijk kan stylen in CSS, dit heb ik dus ook toegepast.
![formulier](images/huiswerk/Formulier.png)

Ook heb ik de video's bekeken en de artikels gelezen.

## 30-11-2026

In de les vandaag heb ik samen met norwin onderzoek gedaan naar 2 websites en hoe zij gebruik maken van cookies. Hieruit hebben we gehaald dat het op verschillende manieren kan en dat sommige duidelijk zijn dan andere van wat er met je gegevens gebeurt. Bij 1 site konden we zelfs niet eens een video kijken als we de cookies weigerde, dit vonden wij bizar.

![Cookies onderzoek 1](images/huiswerk/CookiesOnderzoek1.JPG)
![Cookies onderzoek 2](images/huiswerk/CookiesOnderzoek2.JPG)

### checkout

1. Een element die een groot deel van de website selecteert zoals bijvoorbeeld header of section.
2. Elke header is een bepaalde grootte/stijl voor titels op een pagina.
3. Dit wist ik al, ik klik meestal om minimale of alleen essentiële cookies.

## 27-11-2026

In de les hebben we vandaag meerdere opdrachten gedaan en hebben we ook een zelfevaluatie ingevuld.

![zelfevaluatie1](images/huiswerk/zelfevaluatie1.JPG)
![zelfevaluatie2](images/huiswerk/zelfevaluatie2.JPG)
![zelfevaluatie3](images/huiswerk/zelfevaluatie3.JPG)

## 25-11-2026

Vandaag ben ik begonnen met het toevoegen van de rest van de reizen, ik heb nu 4 reizen. Vervolgens ben ik begonnen met het maken van een light en dark versie, hiervoor heb ik bedacht dat ik voor de light versie lichte kleuren van de fotos gebruik voor de achtergrond en donkere kleuren uit de fotos voor de dark versie. Hiervoor heb ik gebruik gemaakt van wat ik heb geleerd uit het practicum over light and dark. Vervolgens heb ik de header titel aangepast en het gestyled met css.

Als laatste heb ik de filmrol verpakkingen boven aan het scherm ook echt klikbaar gemaakt met een hover state. Als je hovered dan beweegt het doosje een beetje naarboven en als je klikt scrolt de pagina uitzichzelf naar de bijbehorende filmrol.

Als ik kijk naar de gestalt principes op mijn pagina ben ik denk ik best goed onderweg. Ik maak gebruik van good figure bij de filmroldoosjes, maar ook proximity omdat ze dicht bij elkaar staan. Ook de titels boven de filmrollen staan dicht bij de rol zelf en dat geeft aan dat die titel bij die rol hoort. Ook zijn de blokjes symmetrisch verdeeld over de pagina.

![Light en dark mode, hover states](images/huiswerk/LightDarkHover.png)

## 25-11-2026

Vandaag heb ik een grote sprong gemaakt in mijn ontwerp. Ik wilde graag nog iets anders doen met mijn achtergrond dan een simpele gradient. Ik heb samen met Barbara mijn ontwerp besproken en of ze misschien nog een idee had voor mijn achtergrond. Zij kwam met het idee om de achtergrondkleur te veranderen op basis van de foto die te zien is. Dit vond ik wel een sterk idee omdat ik in mijn visual research ook gehaald had dat foto's van mij gegroepeerd kunnen worden op kleur. Dit breng ik dan soort van terug door de achtergrond aan te passen op basis van een kleur uit de foto. Dit bleek een flinke uitdaging te zijn omdat ik moest uitzoeken hoe je de kleur kan aanpassen met hoeveel procent een foto in beeld is. Uiteindelijk heb ik om hulp gevraagd aan Justus, Diederik, Sanne en een studentassistent hoe ik dit kon doen. Het duurde even maar na feedback van de docenten en een beetje hulp van ChatGPT is het gelukt. Ik heb er wel voor gezorgd dat ik het volledig begrijp en daar heeft Sanne mij ook nog goed bij geholpen.

Hieronder staan twee losse screenshots van kleuren, deze hebben op de website een smooth transition ertussen.

![Achtergrondkleur voorbeeld 1](images/huiswerk/AchtergrondKleur1.png)
![Achtergrondkleur voorbeeld 2](images/huiswerk/AchtergrondKleur2.png)

## 24-11-2026

Ik ben verder gaan werken an mijn website. Ik heb meer verpakkingen van filmrolletjes gemaakt en heb ze ook een soort 3d effect gegeven door borders toe te voegen. Ook zijn deze blokjes nu volledig responsive en passen ze aan aan de grootte van het beeld. Ik wil maken dat wanneer je op de verpakkingen klikt de pagina automatisch scrolt naar de correcte filmrol met foto's, dit moet ik nog doen.

Ik heb een custom font gebruikt met font face, deze had ik gehaald uit mijn research waar ik had gekeken naar meerdere fonts die zouden passen bij het idee. Ik heb gebruik gemaakt van StintUltaExpanded, dit heeft een soort old school look dat past bij de filmrolletjes.

Ook heb ik de achtergrond nu veranderd naar een gradient die steeds blauwer wordt naarmate je scrolt. Dit idee heb ik uit mijn visual research gehaald waar er gebruik gemaakt werd van veel blauwe kleuren en gradients. Ik vind het nu alleen nog niet echt mooi en zou graag iets anders willen doen met de achtergrond dus dit staat nog open voor verandering.

![Filmrol blokjes en fonts](images/huiswerk/Filmrolblokjes.png)

## 23-11-2026

Vandaag reden mijn bussen helaas niet vanwege staking. Ik ben dus thuis zelf begonnen.
Nu ik de filmrol al gemaakt heb heb ik het gevoel dat het nog te simpel is. Ik wil maken dat ik op een manier de filmrol kan wisselen per reis. Ik kwam dus op het idee om bovenaan de pagina een soort grid of vakjes te maken in de kleuren van filmrol verpakkingen met de namen van de landen erop. Als je er dan op 1 klikt scrollt de pagina vanzelf naarbeneden naar die rol van foto's. Ik heb een schets hiervan gemaakt:
![schets film verpakkingen](images/huiswerk/schetsfilmrol1.jpeg)

## 22-11-2026

### Grid practicum gedaan en geoefend.

Dit vond ik erg handig omdat ik denk dat ik zelf ook grids nodig ga hebben op mijn pagina.

### filmrol gemaakt in HTML met mijn eigen fotos en gestyled in css.

Ik heb de eerste versie van mijn filmrol gemaakt. Het moeilijkste hiervan was de css. Ik heb gebruik gemaakt van de gradients waar we mee geoefend hadden in het practicum. Ik wilde het helemaal zelf doen dus ik heb veel nog op moeten zoeken of moeten vragen aan AI, maar heb AI het niet laten schrijven. Uiteindelijk ben ik eruit gekomen en weet ik ook helemaal hoe het werkt.

## 20-11-2026

begonnen aan het maken van mijn html pagina. Ik heb ook feedback gehad op mijn schetsen van de docent. Ik had eerst het idee om een soort camera te maken waar dan filmrol uitkomt met mijn foto's erop. Dit heb ik na feedback toch geschrapt omdat het dan een 'apparaat in een apparaat' is. Ik kan dus beter echt gebruik maken van het scherm dat ik al heb.

### checkout, welk feedback heb je ontvangen?

batuhan:
De stijl bepalen van zijn onderwerp, kleuren, contrast etc.

## 18-11-2026

### presenteren aan Norwin en andersom

Tips van Norwin:

1. categorieen maken van de fotos.

Norwin:

1. Interactief leren door te spelen/simuleren
2. misschien meer visuele optische illusies
3. leerzaam, toegankelijk, eenvoudig
4. Simpel maken van concepten die op het eerste oog moeilijker lijken dan ze zijn.
5. Interactieve spellen / experimenten / videos.
6. Ik wil mijn Digital Garden laten gaan over optische illusies, kansberekeningen en de werking van menselijk brein.
   en wil dat laten zien door interactieve spellen en elementen aan content te tonen.
   Ik begin met een stukje eigen content over waarom het leuk en belangrijk is om over te leren . ​
   Als het begin is gemaakt kan ik mijn Garden verder uitbreiden door verschillende concepten aan elkaar te koppelen.

Een sfeerwoord dat past bij mijn onderwerp fotografie is denk ik avontuurlijk omdat ik vooral mijn fotos op reizen maak.

### 3 stappen visual research

Ik heb de 3 stappen van visual research uitgevoerd. Ik heb hieruit gehaald dat ik vooral organische vormen ga gebruiken, met blauw en groene kleuren. Het moet een abstracte manier zijn van natuur weergeven.

### Crazy 8

Ook heb ik vandaag een crazy 8 uitgevoerd waar ik in korte tijd 8 ideeen heb geschetst voor mijn garden. Hieruit heb ik gehaald dat ik eigenlijk iets wil doen met dat er een soort filmrol per reis uit de camera komt en deze vervolgens ontwikkelt wordt en dus de fotos zichtbaar worden.

### 5 schetsen

Ik heb 5 mobile first schetsen gemaakt van wat ideeen van de crazy 8, ik moet nog bepalen welke ik verder uit ga werken maar dit heeft me wel op goede ideeen gebracht:

![eerste 2 schetsen](images/huiswerk/5schetsen2.JPG)
![laatste 3 schetsen](images/huiswerk/5schetsen1.JPG)

### kleurenpalet

Ik heb twee kleurenpalleten gemaakt, light en dark mode. Hiervoor heb ik gebruik gemaakt van de afbeeldingen van mijn visual research, vooral groen en blauw.
![Kleuren Light mode](images/huiswerk/ColorsLightmode.png)
![Kleuren Dark mode](images/huiswerk/ColorsDarkmode.png)

### font ideeën

Ik heb ook gekeken voor wat ideeën voor fonts dat ik kan gebruiken, omdat ik waarschijnlijk iets met filmrollen/polaroids wil doen in mijn ontwerp denk ik dat hier een wat 'old school' stijl fonts goed bij passen. Ik heb dus een selectie gemaakt van een aantal die mij aanspraken. Ik wil dus niet simpel modern sans serif waarschijnlijk.

![Fonts](images/huiswerk/FontOpties.png)

### gradients en colors practica

Als laatste heb ik het practica gedaan over gradients en colors. Ik heb hier veel geleerd.

![gradient oefening 1](images/huiswerk/gradients1.png)
![gradient oefening 2](images/huiswerk/gradients2.png)

### checkout

1. Het gevoel dat je ontwerp kan brengen en wat voor visuele elementen daar bij horen.
2. Kans berekeningen en optische illusies. Doormiddel van interactieve spellen/elementen
3. Het dobbeelsteen idee waar het getal waar het op land het je brengt naar dat experiment en het verbonden web idee.

## 17-11-2026

Vandaag heb ik mijn html presentatie gemaakt over fotografie.

Ook heb ik de oefening over light en dark mode thuis gedaan. Hier heb ik geleerd hoe ik pagina's kan aanpassen aan de light of dark mode instelling van het systeem of met knoppen op de pagina. Ook heb ik geleerd hoe je de afbeeldingen kan aanpassen op basis van het beeldschermgrootte.
![Lightmode](images/huiswerk/licht1.png)
![Darkmode](images/huiswerk/donker1.png)

### responsive images

![Responsive Image](images/huiswerk/responsiveimage.png)

## 16-11-2026

### Onderzoek webby-ness van andere digitial gardens

Ik en Norwin hebben samen gekeken naar digital gardens van anderen. Hier hebben we er 2 van uitgekozen: churchbasement.org en mikemai.net. Vervolgens hebben op een formulier ingevuld welke we wel en niet webby vonden.
![webby of niet1](images/huiswerk/Webby1.JPG)

Daarna hebben wij samen met Luke en Batuhan ook gekeken naar hun websites en zij naar die van ons en vergeleken welke van die het meest en misnt webby is. Hier hebben we uitgehaald welke elementen wel en niet er voor zorgen dat het webby is. We merkten vooral dat het lag aan de toegankelijkheid.

![webby of niet1](images/huiswerk/Webby2.JPG)

### Mijn digital garden eerste idee

Ik zou graag voor mijn garden iets willen doen met fotografie. Ik wil dit graag interactief maken en met animaties. Bijvoorbeeld een camera die je kan gebruiken waar mijn foto's uit komen. Ik had bij een website gezien dat je een soort geanimeerde gradient kan maken, dit lijkt mij best cool.

Voor de content kan ik gebruik maken van foto's die ik zelf heb gemaakt op allemaal verschillende reizen die ik heb gedaan. Ik kan dus ook vertellen over waarom ik de foto heb genomen en waarom ik hem leuk vindt. Het is vooral informerend en als een soort inspiratie voor anderen.

Vooral eigen content denk ik maar misschien fotografen die mij inspireren. Ik denk als ik vertel wat hun werk voor mij betekent en waarom dat invloed heeft op mijn foto's dat dat wel als mijn eigen beschouwd kan worden. Ik moet wel altijd hun bronnen vermelden.

Vooral via beeld kan het ervaren worden. Maar misschien kan nog iets van muziek op de achtergrond toevoegen. Bijvoorbeeld een nummer uit het specifieke land waar ik geweest ben. Ook doe ik af en toe videografie wat ik eventueel nog zou kunnen toevoegen.

### Checkout met Hale

1. Digital gardens zijn vaak een persoonlijke verzameling van allemaal interesses en experimenten. En een reguliere webstie zijn vaak formeel en van een bedrijf met een doel.
2. Animaties, interactie, toegankelijkheid, vormgeving, typografie, goed schaalbaar.
3. Hale wilt een website maken waar ze de atomic habits van een boek gaat uitleggen en hoe dat past bij haar.

## 13-11-2026

Vandaag was de les van nicky uitgevallen dus heb ik zelf de opdracht van de Wok To Walk gemaakt. We moesten bedenken hoe we het menu digitaal konden maken. Ik heb dit gedaan in figma. Ik heb gebruik gemaakt van ronde selectievakjes wanneer je maar 1 optie mag kiezen, en vierkante selectie vakjes wanneer je er meerdere mag kiezen.
![wok to walk redesign 1](images/huiswerk/woktowalk1.png)
![wok to walk redesign 2](images/huiswerk/woktowalk2.png)

Vervolgens hebben we een les gehad waar we leerden beter schetsen. We hebben eerst wat oefeningen gedaan waar we verschillende lijnen moesten trekken en vormen moesten tekenen. Daarna had ik een app uitgekozen om na te gaan schetsen met de nieuwe technieken. Ik heb hier geleerd hoe de balans tussen kwaliteit en snelheid eruit ziet en hoe je interacties/animaties kan schetsen. Ik heb Instagram geschetst.

![Instagram schets](images/huiswerk/Instagramschets.JPG)

## 11-11-2026

Vandaag heb ik gemaakt en geleerd hoe ik met CSS mijn html pagina mooier en functioneler kan maken. Ik heb geleerd over variabelen, buttons met hovers, labels en forms.

![website mooier en functioneler gemaakt1](images/huiswerk/paginafotografie1.png)
![website mooier en functioneler gemaakt2](images/huiswerk/paginafotografie2.png)

Ook heb ik in de tweede les veel geleerd over fonts en hoe je ze kan manipuleren en hoe je eigen fonts kan toevoegen.
Ik heb voor opdracht 1 twee voorbeelden na moeten maken:
![Fonts namaken](images/huiswerk/Opdracht1fonts.png)

Daarna heb ik gekozen om nog 1 simpele na te maken en 1 gemiddelde moeilijkheidsgraad:
![Fonts namaken 2](images/huiswerk/Opdracht2fonts.png)

## 10-11-2026

Voorbereidings opdracht Practische CSS en fonts met kleur en effecten gedaan.

## 9-11-2026

Als je een aapssing doet in je code dan kan je deze via source control committen naar je website.

Ik heb gezoen om mijn naam matsvanetten als domeinnaam te gebruiken, deze hebben we gekoppeld door DNS adressen aan te pasen zodat het verbonden is met github. Ik wacht alleen nu nog op de DNS check.

Een source hosting platform is een pagina waarop je jou website bestanden kan uploaden en ook live op het web zetten, wij hebben gekozen voor github omdat het gratis is en je makkelijk kan kopellen aan VSC.
