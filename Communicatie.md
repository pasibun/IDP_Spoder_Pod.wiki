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
**SensorService -> RouterServise -> VisionService**

Vision doet zijn kunstje en stuurt de gegevens door aan de AIService     
**VisionService -> Camera Script**
**VisionService -> RouterService -> AIService**

AIService bepaald waar de spin heen moet    
**AIService -> RouterServise -> MovementService**


## HttpService
Data wordt opgehaald vanuit een file op de Adruino, dit wordt uitgelezen door de SensorService. Deze data wordt geformatteerd in een Json format door de logger en vervolgens doorgestuurd naar de HttpService.  
**SensorService -> RouterServise -> Logger -> HTTPService**

Deze data wordt vervolgens doorgestuurd naar de Webapp  
**HTTPService -> Webapp**


## ControlService 
De controlService controleert in welke modes de spin zit.
**ControlService -> RouterServise -> AiService**


## SensorService 
**SensorService -> RouterServise -> VisionService**
**SensorService -> RouterServise -> Logger -> HTTPService**
**SensorService -> RouterService -> AIService**