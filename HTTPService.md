#HTTPService
De HTTP Service verzorgt de communicatie tussen alle verbonden clients en de spin. Hij verstuurt alle data die binnenkomt via de Router Service, die de data krijgt toegespeelt door de Logger Service. Zie het stukje Logger Service voor meer detail over de werking hiervan. 

#Data
De data die naar elke client wordt verstuurd is geformatteerd naar JSON data. Hiervoor is gekozen omdat JSON weinig data kost om te schrijven en het makkelijk uit te lezen. Het wordt dan ook als het dunnere neefje van XML gezien.

#Sockets
De AppSocket component van de HTTP Service(C_HTTPAppSocket) verzorgt dat de communicatie mogelijk is. 
Ten eerste start het de Application Server op (U_HTTPAppServer). Deze Utility is een server socket die constant luistert op poort 8080 of er clients zijn die een verbinding zoeken. Deze clienten worden opgeslagen in een lijst, en worden bij het binnenkomen van data (van de RouterService) naar deze clients doorgesturd. 

