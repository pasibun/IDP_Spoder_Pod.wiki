File Actions heeft alle read en write methodes in zich die data schrijft naar en leest vanaf ttyAMA0. 

Hierin zitten de methodes read() en write(List<Byte> message) samen met turnList(byte[] array) en turnArray(List<Byte> winList). 
De turnArray en turnList methode veranderen beide meegegeven data waardes in een omgestelde data waarde, zodat ze goed verwerkt kunnen worden. 

###Read
De read methode haalt alle berichten op die in ttyAMA0 staan. Al deze data wordt in een array gezet, wordt weer teruggegeven om door geintresseerden te worden omgezet. Het leesbaar maken moet echter wel gebeuren door de Decoder. 

###Write
De write methode schrijft een versleuteld bericht naar ttyAMA0. 
Dit wordt gedaan door een filestream en bufferedwriter te openen. Nadat elke byte is geschreven wordt de stream en de writer weer gesloten, om ervoor te zorgen dat er geen fouten kunnen optreden die worden veroorzaakt door het in gebruik zijn van het device. 
