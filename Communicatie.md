Welke service communiceren met elkaar.

AIService -> RouterServise -> MovementService
ControlService -> RouterServise -> AiService
HTTPService -> Webapp
MovementService -> Adruino
SensorService -> RouterServise -> VisionService
SensorService -> RouterServise -> Logger -> HTTPService
VisionService -> RouterService -> AIService

## Vision
Bericht komt binnen vanuit de controller    

* SensorService -> RouterServise -> VisionService
Vision doet zijn kunstje en stuurt de gegevens door aan de AIService     

* VisionService -> Camera Script
* VisionService -> RouterService -> AIService
AIService bepaald waar de spin heen moet    

* AIService -> RouterServise -> MovementService