### Welcome to the slutprojekt-wu2-Zaloz64 wiki!

## lektion 1
Jag fixade allt jah behövde för att starta arbetet som att ladda ner routes och scss för projektet samt konfigurera dem. Att fixa routesen gick snabbt då jag hade redan installerat det i ett eget personligt project innan. Men att sedan få scss ett fungera tog sin tid då jag laddade ner fel verision så jag fick avinstallera och ladda ner på nytt igen efter råd på stackoverflow. Seddan skapade jag de tre sidorna som jag kommer behöva som är landing page, collection och användarens favoriter.

## lektion 2
Denna lektion jobbade jag på att få apit att fungera så att jag kan använda den till sidan. Det tog lite tid att få det fungera att hämta datan då jag inte har gjort det innan med javascript. Jag sökte runt och kollade på några exempel på hur andra hade gjort och kunde då lista ut hur jag borde göra. Sedan började jag med att designa första sidan och programmera klart den så att jag inte behöver tänka på den senare. 

## lektion 3
Idag jobbade jag med APIt samt sökningen på hemsidan så att användaren ska kunna kolla på olika hundar. Användaren kan välja bland flera olika alternativ på sidan för att sortera vilka hundar dem vill se. Det finns utefter orning (random, stigande ordning eller fallande ordning), hundras och typ av bild (animerad, statisk eller båda). Användaren kan även bläddra mellan flera sidor. Det jag gjorde för att få datan från apit mer dynamiskt var att strängintepolera in de olika vilkoren som ordning, type och sida. Det som var svårt var att få alla hundraser att ittereras ut under select och kunna selecta en. Den tar endast den första även om jag väljer en annan. Det beror förmodligen på att jag hämtar datan när jag trycker på den och då hämtar den igen efter att jag har valt den. Det jag egentligen behöver göra är att hämta datan när sidan laddas in eller liknande men är inte hundra på hur man ska göra det i vue. Så detta blir uppdraget att göra nästa lektion eller hemma innan lektionen. 

## lektion 4
Sedan sist hade jag implementerar de olika crud funktionerna och skapat funktionaliteten till en pintrest för hundar. Det gick relativt snabbt efter att jag hade lärt mig hur man faktiskt använde props.  

Under denna lektion jobbade jag med att fixa två grejer. Den första var så att jag kunde lägga till bilder i ett tomt album. Det var en relativt lätt lösning till problemet då det är endast att kolla ifall pictures är undefined eller null och sedan skapa en ny item (key/value). Dock så hade jag tagit bort en variabel förra gången jag jobbade med projektet som jag behövde till detta så det tog ett tag att hitta men snabbt att åter implementera variabeln och dess funktion. Sedan gick jag vidare till att fixa så att man kan söka efter hundraser som man vill se. Detta blev lite komplicerat då apit fungerar så att man endast får informationen om hundrasen man söker efter och inte bilden. Dock får man med sig id:t för bilden så då var jag tvungen att gå igenom alla hundar som är just den hundrasen och göra en till get request för att få all information jag behöver. Jag gjorde en foreach loop vilket man inte ska göra när man vill göra flera requests. Sedan gjorde jag istället en for loop vilket fungerade. Dock så har jag inte riktigt föståt varför det fungerar med en for loop och inte foreach. 



