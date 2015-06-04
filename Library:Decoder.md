In de decoder klasse wordt versleutelde data leesbaar gemaakt. 
De data komt uit hetzelfde bestand waarnaaa geschreven wordt, namelijk ttyAMA0. Deze data komt vant de verschillende componenten op de spin, zoals de servos, de afstandsmeter of de gyroscoop. 

Met behulp van deze data kunnen er beslisingen worden gemaakt door andere services, zoals de AI service. 

Een voorbeeld van het oncijferen van een bericht:<br>
**De sensorservice leest de berichten die binnenkomen uit het bestand. Er is L_FileAction.read() aangeroepen en de binnengekomen data is gezet in de bytelijst readList.**

Om de data in readList verder te ontcijferen, wordt L_Decoder.recieveMsg(readList) aangeroepen. Als we de data printen, zien we de volgende data:<br>
00000011: 3 (checksum)<br>
00000010: 2 (destination)<br>
00000011: 3 (type)<br>
00000001: 1 (id)<br>
00000100: 4 (short)<br>
01111000: 120 (short)<br>
00000010: 2 (cobsbyte)<br>
00000000: 0 (zero)<br>
<br>
Hier zien we een lijst van bytes, met daarachter wat het inhoudt.
haalt eerste de cobsbytes eruit. Dit wordt gedaan door naar de een-na-laatste byte te kijken. Deze geeft aan hoeveel terug er een lege byte is. In dit geval is het patroon 2-4-2. De laatste cobsbyte in het patroon wijst naar een index VOOR het bericht. Elke cobsbyte wordt naar zijn oorsprongkelijke 0 gezet.

De data ziet er hierna uit als dit:<br>
00000011: 3 (checksum)<br>
00000000: 0 (destination)<br>
00000011: 3 (type)<br>
00000001: 1 (id)<br>
00000100: 0 (short)<br>
01111000: 120 (short)<br>
00000010: 0 (cobsbyte)<br>
00000000: 0 (zero)<br>

Hierna wordt de checksum gecontroleerd. Dit is het optellen van alle waardes in het bericht. Als deze niet goed is, wordt het bericht weggegooid. Anders worden alle waardes van het data pakket eruit gehaald. Dat zijn:<br>
00000011: 3 (type)<br>
00000001: 1 (id)<br>
00000100: 0 (short)<br>
01111000: 120 (short)<br>

Deze worden in een lijst met objecten genamd DataPackage gezet. Elk van deze objecten heeft een getter die deze data kan geven aan iedereen die hier om vraagt. 