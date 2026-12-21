Denna fil är skriven med [MarkDown](https://www.markdownguide.org/basic-syntax/)  
Den går att redigera direkt i Gitlab (klicka på Edit, välj "Edit single file")  

Uppdatera statusrapporten **senast** kl 16 varje måndag, enligt Leveranser och deadlines i Lisam.  
Glöm inte att även uppdatera tidplanen.  

# Statusrapport Grupp G12
Svara på följande frågor i statusrapporten varje vecka:
1. Vilka framsteg har gjorts sedan förra tidrapporten?
2. Finns det några problem?
3. Vad ska göras kommande vecka?


## Statusrapport t o m  Vecka 44 (Grupp G12) (rapporteras måndag v45)

1. Vilka framsteg har gjorts sedan förra tidrapporten? 

Det är möjligt att styra robotarmen samt motorn, läsa linjesensorn och ultraljudssensorn. Kommunikationsprotokoll (UART) mellan Raspberry Pi och Atmega korten etablerat. Och Raspberry Pi kan kopplas till en PC via en hotspot.  

2. Finns det några problem? 

Finns inga kända problem just nu.  

3. Vad ska göras under den kommande veckan? 

Integration mellan kommunikationsmodul och styrmodul, sedan testa det. Samt att kunna läsa av gyrosensorn.  

Bestämma alla otillåtna rörelser för robotarmen för att hindra den att gå sönder. Sedan kunna göra bestämda rörelser från Raspberry:n. 

Färdigställ kommunikationen med sensorerna, samt påbörja kommunikationen från sensormodulen till Raspberry:n 


## Statusrapport för v45 (Grupp G12) (rapporteras måndag v46)

1. Vilka framsteg har gjorts sedan förra tidrapporten?
GUI påbörjat. sensorerna, motor, armen kan plocka upp varor, uart klart.


2. Finns det några problem?
nej.

3. Vad ska göras kommande vecka?
Kommunikation mellan sensormodul och raspberry pi, hotspot och kommunikationmodul,
och jobba på gui. 


## Statusrapport för v46 (Grupp 12) (rapporteras måndag v47)

1. Vilka framsteg har gjorts sedan förra tidrapporten? Main funktionen travel i AI har gjorts framsteg med, 
Ett fungerande GUI där man kan placera varorna, distansen till hinder. 

2. Finns det några problem? Lite krångligt med hotspot anslutningen. Hinder detection behöver integreras till AI, path finding elgoritmen behöver justeras. PD reglering, detection och urskiljning av crossroas/hinder(linjesensor). 

3. Vad ska göras kommande vecka? Hinder detection behöver integreras till AI, path finding elgoritmen behöver justeras.
PD reglering, detection och urskiljning av crossroas/hinder(linjesensor). 


## Statusrapport för v47 (Grupp 12) (rapporteras måndag v48)

1. Vilka framsteg har gjorts sedan förra tidrapporten? Byggt en plan och roboten kan navigera banan. Har även buggtestat autonomkörningen, PD-reglering samt korsningsdetektion. 

2. Finns det några problem? Att köra till flera mål, samt finjustera PD-reglering så att den ska köra mer rakt.

3. Vad ska göras kommande vecka? 
*Finjustera PD-regleringen,
*Upphämtning av robot,
*AI ska kunna köra till flera mål,
*Hinderdetektion.


## Utökad statusrapport för v48 (Grupp 12) (rapporteras måndag v49)

1. Vilken funktionalitet har roboten idag?

Roboten kan köra igenom banan ungefär 50% av tiden. Den klarar av att navigera till de olika målen. Den har en fungerande hinderupptäckning där den kan bygga en ny rutt efter. Man kan styra armen till två olika pick up lägen och där efter manuellt plocka upp varan.

2. Vilken funktionalitet återstår?

Det kvarstår att fixa att armen kan lägga varan i korgen efter att den har plockat upp den. Att ta av korgen när den har kommit tillbaka till målet saknas också. Även en funtkion för att få den att lyckas köra tillbaka på banan ifall den lyckas av saknas i nu läget.

3. Beskriv eventuella tekniska problem.

Nuvarande problem är att lyckas hålla den på linjen hela tiden och att efter en sväng alltid ställa sig rakt. Det största problemet är svängen i början/slutet av banan som är svårare att följa än raka linjerna.  

4. Hur mycket tid har ni kvar av budgeterade timmar?

422 timmar.

5. Hur många timmar har respektive projektmedlem kvar att leverera (för att nå målet på 160 timmar). Fyll i svaret i tabellen nedan.

| Person              | Totalt budgeterat | Redovisade timmar | Kvar att leverera |
|---                  |---                |---                |---                |
| Jonathan Björkdahl  | 160               | 90                | 70                |
| Sven Nordberg       | 160               | 109               | 51                |
| Saga Keisala        | 160               | 97                | 63                |
| Zaki Hasa           | 160               | 94                | 66                |
| Otto Holmberg       | 160               | 119               | 41                |
| Isabella Hagberg    | 160               | 88                | 72                |
| Isak Petersson      | 160               | 102               | 58                |

6. Hur ska de kvarvarande timmarna fördelas för respektive projektmedlem över kvarvarande veckor? Fyll i svaret i tabellen nedan.

Arbetstabell (timmar/vecka):

| Person              | v49 | v50 | v51 | Totalt |
|---                  |---  |---  |---  |---     |
| Jonathan Björkdahl  | 20  | 20  | 30  | 70     |
| Sven Nordberg       | 15  | 16  | 20  | 51     |
| Saga Keisala        | 18  | 18  | 27  | 63     |
| Zaki Hasa           | 20  | 20  | 26  | 66     |
| Otto Holmberg       | 12  | 12  | 17  | 41     |
| Isabella Hagberg    | 21  | 21  | 30  | 72     |
| Isak Petersson      | 16  | 16  | 24  | 58     |

7. Redovisa vilka aktiviteter som respektive person ska arbeta med:

Jonathan Björkdahl: Arm positionering, slutgiltig integrering, teknisk dokumentation, efterstudie
Sven Nordberg:      Arm positionering, slutgiltig integrering, teknisk dokumentation, efterstudie
Saga Keisala:       Slutgiltig integrering, teknisk dokumentation, efterstudie
Zaki Hasa:          Slutgiltig integrering, teknisk dokumentation, efterstudie
Otto Holmberg:      Slutgiltig integrering, teknisk dokumentation, efterstudie
Isabella Hagberg:   Slutgiltig integrering, teknisk dokumentation, efterstudie
Isak Petersson:     Slutgiltig integrering, teknisk dokumentation, efterstudie

8. Är arbetsbelastningen jämn i gruppen? Om inte, ange orsak och vilken åtgärd ni vidtar för att jämna ut belastningen.

Ganska jämn fördelning. Vi har haft tre sjukfall som har gjort det svårt att delta i aktiviteter som behövs ta på plats. Det är också många som har kurser som krockar med projekttiderna. För att jämna upp det så ska det balanseras med sista dokumenteringen som teknisk dokumentation och efterstudie. Annars är det svårt att tilldela individuella aktiviter då vi är väldigt nära på att få allt att fungera.

9. Beskriv eventuella samarbetsproblem

Det går bra.


## Statusrapport för v49 (Grupp 12) (rapporteras måndag v50)

1. Vilka framsteg har gjorts sedan förra tidrapporten?

Vi har en funktion för att hitta tillbaka på linjen ifall att den åker av. Den klarar någorlunda av att lägga på varan autonomnt med möjlighet för manuell styrning ifall roboten inte står rätt positionerad. Vi har även gjort antal bug-fixar för att öka tillförlitligheten.

2. Finns det några problem?

Servo:n på robotarmen lägger av ibland, tros vara spänningsproblem för stunden. Nuvarande implementation av kartan är hårdkodad och behövs byggas om till att bli inmatad från GUI.

3. Vad ska göras kommande vecka?

Roboten ska kunna plocka av korgen av roboten. Ett stopp som fungerar konsekvent från GUI:t. Brytare mellan autonom och manuell styrning i GUI. Inmatning av reglerparametrar till PD reglering från GUI. Öka tillförlitligheten till 75% för att uppnå krav. Få klart teknisk dokumentation och användarhandledning. 

## Statusrapport för v50 (Grupp 12) (rapporteras måndag v51)

1. Vilka framsteg har gjorts sedan förra tidrapporten?
Vi har en godkänd produkt, gjort klart teknisk dokumentation och användar handledning, påbörjat med efterstudie och presentationen.

2. Finns det några problem?
Inga problem

3. Vad ska göras kommande vecka?
Göra klart sista dokument, hålla presentaion och vara med i tävling.

## Avslutande statusrapport (Grupp 12) (rapporteras fredag v51)

1. Lämna in en uppdaterad tidplan med arbetad tid för samtliga projektmedlemmar.