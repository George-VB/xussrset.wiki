# Feature request: 

Recalculate vehicle capacity and weight after updating random bits with TRIGGER_VEHICLE_UNLOAD_ALL trigger

# Gameplay profit:

Some vehicles are designed to transport cargoes in a way, when you can see the cargo (pipes, wood logs, vehicles) or the cargo shell (like boxes, containers etc.). Such vehicles are more pleasant for players because they provide a lot of eyecandy. However, it looks a bit strange, when visually different objects (like 2 20-th containers and 20-th and a 40-th containers) have the same weight and amount of cargo transported. 
Possible solutions:
-	Not to change graphics (same wagon always have the same cargo graphics) – causes to lose  most of attractiveness 
-	Use same capacity and weight (the way xUSSR set does now) – does not look nice
-	(new feature) – recalculate capacity and weight after random bits are updated with TRIGGER_VEHICLE_UNLOAD_ALL trigger.
Currently changing capacity and weight depending on random bits (even only whose, that are changed with TRIGGER_VEHICLE_UNLOAD_ALL trigger) causes crashes, because the change happens not when the vehicle is empty (when trigger is applied), but sometime later, when it has cargo.
