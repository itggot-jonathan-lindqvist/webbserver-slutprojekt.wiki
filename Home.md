# Utvecklingsdagbok 
## 2018-03-15
### Idag:
Idag började jag tänka på idéer som jag kunder göra som slutprojekt. Tänkte förts på ett chattrum men kände att det skulle vara svårt så tänkte på andra alternativ dock slutade det med att jag valde chattrum/kontaktlista. Efter att valet var klart skrev jag på projektplanen som innehåller idebeskrivning, funktioner och skisser. Jag gjorde klart massa skisser och påbörjade ER-diagram.
### Det svåra:
Jag upplevde att ER-diagram var svårt, inte riktigt bekväm med hur man skapar dem. Löste inte detta denna gången.
### Nästa gång: 
Målet nästa gång är att göra klart ER-diagrammet och påbörja skapandet av sidan. Det innefattar databas och inloggningssystem.
## 2018-03-22
### Idag:
Fortsatte med projektbeskrivningen. La till filstruktur och ER-diagram.
### Det svåra: 
Hade lite problem med er-diagramet då relationerna är svåra för mig men löste det efter ett tag, förhoppningsvis.
### Nästa gång:
Inom det kommande dagarna hoppas jag att bli klar med projektbeskrivningen helt och sedan kunna påbörja inloggnings-funktionen. 
## 2018-03-27
### Idag: 
Gjorde klart projektbeskrivningen, dock glömde jag att lägga in databasen i filstrukturen. Sedan började jag på inloggningen och registrering av konton, det som saknas är det faktumet att man inte kan skapa konton än. Det är alltså inte kopplat till databasen. Gjorde även lite CSS.
### Det svåra: 
Inga direkta problem idag då det var simpla grejer som gjordes, glömde dock av simpla saker såsom hur man länkar css men löste det snabbt. Annars var det bara små problem med css så inget viktigt som kan påverka funktionerna.
### Nästa gång:
Koppla databasen så man faktiskt kan göra konton. Påbörja även "Home" vyn eventuellt "My Profile" också.
## 2018-03-28
### Idag: 
Koppla som bestämt innan databasen med hemsidan så att man faktiskt kan göra ett konto. Dock kunde jag inte fortsätta vidare med "Home" eller "My Profile". Gjorde lite CSS till sidan också men inte mycket alls, gjorde även lite felhantering för skapandet av ett konto men funkar inte till 100%.
### Det svåra:
Hade först problem med att databasen inte kunde hittas men problemet låg i att jag inte hade "sqlite3" gem:en. Efter att jag la till det löste sig det. Problem som inte riktigt har löst sig än men är inte viktigt för sidan är felhanteringen för registrering. Vet inte vad det beror på.
### Nästa gång:
Jobba vidare med "Home" samt kanske implementera ett global chatt med hjälp av websockets. Eller förbättra koden genom moduler.
## 2018-03-29
### Idag:
Idag blev jag klar faktiskt klar med projektbeskrivningen (hoppas jag), det som behövdes fixas var motivering till filstrukturen. Sedan gav jag mig på att fixa en snygg/smidig meny till sidan. Efter det fixa jag model/module fil som sköter koden som kommunicerar med databasen, alltså städade jag upp lite i koden. 
### Det svåra:
Menyn blev helt misslyckad och får lösas senare, försökte lite saker som jag inte var bekväm med men får kö på något simplare. Sedan ville "module" fungera helt i början men det var på grund av ett simpelt misstag med argument som jag missade först. 
### Nästa gång:
Gör "Home" sidan...
## 2018-03-29
### Idag:
Idag lyckades jag göra en fungerande NAV men den är inte lika snygg, nästa steg var att lära mig websockets för att skapa en globalchatt på första sidan. Lyckades inte. Följde först en guide med json och php, sen försökte jag med en helt annan websocket, denna funka inte heller.
### Det svåra:
Fick inte websockets att fungera. Först förstodd jag inte json eller php. Sedan med den andra websocket krashcar hela programmet. Får även massa errors. Vet inte varför.
### Nästa gång: 
Försök lösa problem med websockets. Eller skapa ett eget system för en chatt.
## 2018-04-18
### Idag: 
Det jag gjorde idag var att jag skräpade websockets iden och kör på ett mer "budget" sätt och skapar ett eget system. Skapa en mallar för princip allt, nästan allt.
### Det svåra:
Fick iden förklarad för mig av David och förstår inte helt hur det ska fungera. Vet inte hur jag ska bygga upp allt för att kommunikationen mellan sidor och servrar ska bli rätt. Sedan ska jag förstå ".load()" också, aldrig använt innan.
### Nästa gång:
Målet är att få förståelse och skapa minst en global chatt. Samt om tid på något vänster blir över skapa sidan för profiler.
## 2018-04-19
### Idag:
Idag påbörjade jag ett helvete av requests till databasen och sidor som ska få rätt information. Det jag gjorde är att jag ska ha flera olika chattrum för användaren och för detta behöver jag läsa in alla chattrum som den användaren är med. Det blev problematisk, återkommer. Så allt jag gjort har varit att fixa requests och routes.
### Det svåra:
Det svåra är att få en bra förståelse för hur allt ska fungera men det kan vara jag som övertänkt saker eller antar att jag kan göra mer än vad jag kan. Mina reqests funkar inte heller rikitgt men det beror på att jag retunera det som en hash, så det är löst. Men fick error som jag inte vet vad det beror på.
### Nästa gång:
Fixa error. Kontaktlista. Skapa chattrum. Lista alla chattrum.
## 2018-04-21
### Idag:
Idag fixade jag error meddelandet, problemet hade något med hashen att göra men det är löst nu. Senare påbörja jag implementeringen av ".load()", tror jag laddar in jquery fel. Också övervägt om kontaktlista ska finnas eller inte.
### Det svåra: 
Tog tid att lösa problemet. Samt vet jag inte riktigt hur det fungerar med .load().
### Nästa gång:
Få chattrum att fungera. Skapa adminpowers sidan.
## 2018-04-23
### Idag:
Det var tanken att försöka lösa ett error meddelande jag fick med onload och jquery, löste det inte. Dock fortsatte jag vidare med att skapa /adminpowers. Det lyckades jag med.
### Det svåra:
Forutom att inte förstå varför jag får ett error meddelande var det inget svårt. Fick ett annat error meddelande till /adminpowers dock var det för att jag inte hade en funktion som uppdaterade user_value i databasen. Löste det snabbt.
### Nästa gång:
Återigen försöka lösa error-meddelandet.
## 2018-04-24
### IDAG:
Idag gjordes en hel del. Löste problemet, typ. Måste ha hela url:en, alltså alla siffror etc. Vet inte hur jag ska göra det för just nu behöver jag manuellt ändra det varje gång. Sedan påbörja arbetet på "Friends", upptäckte att jag inte tänkt igenom vän iden riktigt, hade inte förberett för att ha vänner på sidan. Istället listas alla användare upp på sidan och sedan ska man kunna söka bland dom. Efter det ska man kunna klicka på dom och tas till deras profil där man kan börja en chatt med dom och om man är admin ska man kunna banna dm också.
### Det svåra: 
Vet som sagt inte hur jag ska lösa mitt problem med url:en, vet vad problemet är men inte lösningen. Sedan har jag ett problem med sök funktionen när man ska söka efter användare på sidan. Får error om att string är nil, vilken den inte bör vara.
### Nästa gång: 
Försöka lösa URL problemet. Fixa error med sökfunktionen. Starta chatt funktion / banna alternativ för admin.
## 2018-04-26
### Idag:
Fixade error med både URL:en och sökfunktionen. Påbörjade även chatten, kan skriva ut meddelande till chatten dock kan man inte se vem som skrev meddelandet. Gjorde om en del kod för att påbörjade att fixa detta. Sedan lite på profil delen där man kan börja en chatt. Sedan gjorde om lite i databasen för att göra det bättre.
### Det svåra:
Vet inte hur jag ska koppla meddelande med rätt person i självaste chatten. Har kopplingen i databasen men inte i chatten. Sedan måste jag ge namn till alla chattrum som ska bestå av namnen av deltagarna, vet inte riktigt hur än. Måste även göra att vemsomhelst inte kan komma in i alla chattrum.
### Nästa gång: 
Fixa starta chatt med någon. Namn på chattrum och om jag hinner så ska man se vem som skriver vad.
## 2018-04-28
### Idag:
Idag gjorde jag inte jättemycket men fixade ett error när man går in på en users sida. Sedan fixade jag knapparna till att börja chatta och att banna användare, dock vet jag inte till hundra om de kommer att fungera sedan gjorde jag routsen men inget i dom.
### Det svåra: 
Inga problem idag då jag inte gjorde särskilt mycket.
### Nästa gång:
En kompis upptäckte ett problem med sidan sist gång då man kunde skapa ett konto utan att fylla i något och med blanksteg också. Måste fixa så man inte kan göra det. Sedan fixa routesen så att man kan starta en chatt och banna användare. Sedan måste jag auktorisera användare för många delar av hemsidan. Efter detta är det lite finlir så borde allt vara klart.
## 2018-04-29
### Idag: 
Fixade så man kan banna/ta bort användare. Tar bort dom helt. Fixa så man kan starta en chatt med personer, även sig själv...
### Det svåra:
Först när man banna en person tog den bort alla chattrum men fixa det. Sedan tog den inte bort alla meddelande med den personen men bör vara fixat nu.
### Nästa gång:
Detta är inte just en lista för nästa gång nu utan en lista på saker som är kvar totalt. Så samma sak som sist; En kompis upptäckte ett problem med sidan sist gång då man kunde skapa ett konto utan att fylla i något och med blanksteg också. Sedan måste jag auktorisera användare för många delar av hemsidan. Efter detta är det lite finlir så borde allt vara klart. Sedan ännu en sak när man är i ett chattrum vet man inte vem som skrivit vad så måste fixa det med.
## 2018-04-30
### Idag:
Idag fixa jag grejen med att man kan göra ett konto med blanksteg och inget. Sedan har jag tyyyyyyyyyyyp gjort att namnet syns innan meddelandet. 
### Det svåra:
Hade lite problem med att formulera if statements till lösenord och användarnamn men löste sig (var segt). Sedan var det enorma problem som jag inte riktigt vet om jag löst än till att visa namnet framför meddelandet. Får det att funka just nu för ett specifikt rum. 
### Nästa gång:
Lite finlir så borde allt vara klart. Typ ännu en sak när man är i ett chattrum vet man inte vem som skrivit vad så måste fixa det med.
## 2018-05-01
### Idag:
Inte super mycket gjort men det var nödvändigt. Fixade registrering då det var formulerat fel, sedan upptäckte jag att jag inte kunde logga ut så la till det. Sedan fixa ett problem där man först kunde se andras chattrum sedan kunde man bara se några av sina egna. Sen finslipa jag lite på chatten för den såg horribel ut.
### Det svåra: 
Inget super svårt utan mer frustrerande. Register if statements var formulerade fel och var tvungna att ändra på dom. Sedan problemet med chattrummen låg i SQL delen då jag hade skrivit fel, skrev "user_1 OR user_2 =?" när det ska vara "user_1 =? OR user_2 =?". 
### Nästa gång:
Auktorisera användare för många delar av hemsidan och finlir!
## 2018-05-02
### Idag:
Idag jobbade jag mycket med att fixa fel på sida, dessa fel innefatta att error meddelande för användaren vissas när hen registrerar sig utan att de gjort något fel. Profil sidan funkade inte alls (länken alltså), man kunde starta två olika chattrum med en person beroende på vem som började chatten, man kunde inte heller ha blanksteg i sitt lösenord. Sedan fixa jag även så att man inte kan ta sig in i ett chattrum som inte tillhör användaren (genom url:en). Finns även ett problem som jag inte vet hur jag ska lösa då sidan inte refeshas (meddelandena iaf).
### Det svåra: 
Hade problem med att auktorisera användarna för chattrummen, först var del fel typ av värde (string, integer etc) sedan tog den bort en från chattrummet om man var med i det, så var tvungen att flippa på lite kod så löste det sig. Sen har jag inte löst refresh problemet. 
### Nästa gång: 
Refrsh problem och auktorisera för att bli admin.
## 2018-05-03
### Idag: 
Massa error fixande, hade några som testade sidan och de hittade massa problem med att göra konton och logga in. Sedan gjorde jag /adminpowers lite med säker då man måste logga in igen för att få admin. Sedan ändrade jag lite i projektbeskrivningen lite, sekvensdiagram och er-diagram. 
### Det svåra: 
Hade massa problem med att lösa allt möjliga problem till register och login, begränsade till a-z och 0-9 sedan max 12 karaktärer. Sedan var jag tvungen att lista ut varför man fick error på login, eller jag visste men var svårt att fixa då jag inte visste exakt hur.
### Nästa gång:
Fixa så jag har en många till många relation i databasen så jag kan få A :(