In de encoder klasse wordt data versleuteld naar een formaat die leesbaar is door de Arduino. 
Voor elke pakket aan data, dat naar elk onderdeel kan worden verstuurd, kan er data aan het bericht worden toegevoegd.

Een voorbeeld van het versleutelen van het bericht:<br>
**De movement service wil data naar de linker voorpoot sturen dat er voor zorgt dat er een stap wordt gezet. De eerste set data gaat dan ook naar het heupmotortje van de spin. <br>Het ID van deze servo is 11. <br>De data die we willen versturen is 70**

###Uitleg 

Omdat dit om bewegingen gaat, wordt het type 1 aangewezen. Omdat het om servo nummer 11 gaat, wordt het id van het pakket 11. De data is 70. 

We beginnen door simpel eerst de methode L_Encoder.addData aan te roepen. Deze neemt de voorgedeclareerde waardes als argumenten. Hierdoor ziet het er hierna uit als : <br>

L_Encoder.addData(1, 11, 70);<br>
_Omdat de methode een byte, byte en short neemt moeten deze vooraf hiernaar gecast worden. In dit geval is dat al gedaan._

Omdat dit maar één keer een data pakket gestuurd hoeft te worden, hoeft ook maar één keer addData aangeroepen te worden. Anders moet er met de overige waardes nogmaals addData aangeroepen worden zodat ze worden toegevoegd het bericht. 

Nadat alles is toegevoegd, wordt met L_Encoder.prepMsg(destination) het bericht afgemaakt. Deze methode zorgt ervoor dat alle lege bytes worden omgezet in een waarde, met behulp van COBS. daarna wordt er een lege byte aan het einde toegevoegd, de destination op de tweede index en uiteindelijk wordt de checksum aan het begin gezet. 

Ons bericht kan worden opgehaald met behulp van L_Encoder.getMsgs();  Deze kan dan naar het bestand worden geschreven. 

