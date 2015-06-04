In de encoder klasse wordt data versleuteld naar een formaat die leesbaar is door de Arduino. 
Voor elke pakket aan data, dat naar elk onderdeel kan worden verstuurd, kan er data aan het bericht worden toegevoegd.

Een voorbeeld van het versleutelen van het bericht:
De Movement service wil naar drie de linker voorpoot sturen dat hij een stap moet zetten. 

Omdat dit om bewegingen gaat, wordt krijgt de type variabele in het bericht, dat voor movement zorgt.