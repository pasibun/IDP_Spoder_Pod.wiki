Er wordt gebruik gemaakt van verschillende libraries om de code in op te slaan die invloed hebben op het externe bestand 'ttyAMA0'. In dit bestand wordt informatie heen en weer gespeeld tussen arduino en de services die informatie ophalen. 

Elk bericht bestaat uit minimaal 4 bytes(8 bits aan informatie), met daarnaast per data pakket 4 extra bytes.
De 4 minimale bytes zijn voor:<br>
1. Checksum; Om ervoor te zorgen dat het bericht correct is.<br>
2. Destination; Bestemming van het bericht.<br>
3. COBS byte; één-na-laatste byte die aangeeft hoeveel index-waardes terug er een lege byte is.<br>
4. Zero byte; geeft het einde van een bericht aan.<br>

De bytes in een data pakket zijn:<br>
1. Type; Wat voor type bericht het is. Zie Sensor Service voor de verschillende waardes.<br>
2. Id; Op welke servo, sensor of ander onderdeel de data betrekking heeft.<br>
3. Het laatste deel van een short. <br>
4. Het eerste deel van een short. Dit kan een terugkomende afstandswaarde van de afstandssensor zijn, of het aantal graden dat naar een servo wordt gestuurd. <br>

##Library:Encoder
In de encoder klasse wordt data versleuteld naar een formaat die leesbaar is door de Arduino. 
Voor elke pakket aan data, dat naar elk onderdeel kan worden verstuurd, kan er data aan het bericht worden toegevoegd.

Een voorbeeld van het versleutelen van het bericht:
De Movement service wil naar drie de linker voorpoot sturen dat hij een stap moet zetten. 

Omdat dit om bewegingen gaat, wordt krijgt de type variabele in het bericht, dat voor movement zorgt.