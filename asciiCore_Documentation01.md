# asciiCore/asciiCore.tcl
Simple particle simulation in ascii art.  
GitHub: https://github.com/YujiSODE/asciiCore  
Wiki: https://github.com/YujiSODE/asciiCore/wiki  
>Copyright (c) 2018 Yuji SODE \<yuji.sode@gmail.com\>  
>This software is released under the MIT License.  
>See LICENSE or http://opensource.org/licenses/mit-license.php
______
## 1. Synopsis
- `::asciiCore::clear;`
- `::asciiCore::getMap;`
- `::asciiCore::xCoord x;`
- `::asciiCore::yCoord y;`
- `::asciiCore::plot id;`
- `::asciiCore::setEnvX name value;`
- `::asciiCore::setEnvY name value;`
- `::asciiCore::getEnvX;`
- `::asciiCore::getEnvY;`
- `::asciiCore::setObject char rho ?xy0? ?v0? ?a0? ?cr?;`
- `::asciiCore::setIsolated id;`
- `::asciiCore::unsetIsolated id;`
- `::asciiCore::setFree id;`
- `::asciiCore::unsetFree id;`
- `::asciiCore::remove ?idList?;`
- `::asciiCore::ifCollision id1 id2;`
- `::asciiCore::getCollision id1 id2;`
- `::asciiCore::step;`
- `::asciiCore::resize w h;`
- `::asciiCore::setScales dw dh;`
- `::asciiCore::reset;`
- `::asciiCore::objectInfo ?idList?;`
- `::asciiCore::run ?n? ?delay?;`
- `::asciiCore::preview ?delay?;`
- `::asciiCore::output_JS ?name?;`

## 2. Description
It generates map list and displays this list.  
Command `::asciiCore::setObject` can define an object and returns object ID. Command `::asciiCore::remove` can remove one or more objects using object ID. Simulation settings can be reset by `::asciiCore::reset;`.  
Command `::asciiCore::run` runs simulation using defined objects. Map data can be cleared using command `::asciiCore::clear`. Simulated result can be output as a single JavaScript file using command `::asciiCore::output_JS`.

## 3. Commands
### `::asciiCore::clear;`
It clears map.

### `::asciiCore::getMap;`
It returns the current map.

### `::asciiCore::xCoord x;` and `::asciiCore::yCoord y;`
These command return horizontal or vertical coordinates. `x` and `y` are numbers.

### `::asciiCore::plot id;`
It plots an object on map using object ID. `id` is object ID.

### `::asciiCore::setEnvX name value;` and `::asciiCore::setEnvY name value;`
These command set environmental acceleration in the horizontal or vertical directions.  
`name` is name of an environmental acceleration. `value` is value of the acceleration.

### `::asciiCore::getEnvX;` and `::asciiCore::getEnvY;`
These command return total of environmental acceleration in the horizontal or vertical direction

### `::asciiCore::setObject char rho ?xy0? ?v0? ?a0? ?cr?;`
It defines an object and returns its ID. 
- `char`: an object character
- `rho`: object density
- `xy0`: a list of initial object position with format of `{x y}`; default value is `{0.0 0.0}`.
- `v0`: a list of initial object velocities with format of `{vx vy}`; default value is `{0.0 0.0}`.
- `a0`: a list of initial object accelerations with format of `{ax ay}`; default value is `{0.0 0.0}`.
- `cr`: coefficient of restitution; default value is `1.0`.

### `::asciiCore::setIsolated id;`
It makes given object isolated from collision. `id` is object ID. This command returns used object ID.

### `::asciiCore::unsetIsolated id;`
It unsets isolation attribute of given object. `id` is object ID. This command returns used object ID.

### `::asciiCore::setFree id;`
It makes given object free from environmental accelerations. `id` is object ID. This command returns used object ID.

### `::asciiCore::unsetFree id;`
It unsets free attribute of given object. `id` is object ID. This command returns used object ID.

### `::asciiCore::remove ?idList?;`
It removes objects with given ID list. All objects are removed if ID list is omitted. `idList` is a list of object IDs.

### `::asciiCore::ifCollision id1 id2;`
It returns if there is collision. Returned value is true when there is collision. `id1` and `id2` are object IDs.

### `::asciiCore::getCollision id1 id2;`
It estimates velocity vectors after collision. `id1` and `id2` are object IDs.

### `::asciiCore::step;`
It calculates next step.

### `::asciiCore::resize w h;`
It resizes map size. `w` and `h` are new width and height for the map.

### `::asciiCore::setScales dw dh;`
It sets new unit scales for map. `dw` and `dh` are positive numbers for map scales.

### `::asciiCore::reset;`
It resets size and scales for map, and removes all objects.

### `::asciiCore::objectInfo ?idList?;`
It returns object information as a list. Information of all objects are returned if ID list is omitted. `idList` is a list of object IDs.

### `::asciiCore::run ?n? ?delay?;`
It runs simulation. `n` is model simulated for n-1 time steps, i.e., 0th step is the initial step. `delay`: delay in milliseconds with default value of `250`

### `::asciiCore::preview ?delay?;`
It shows log of simulation result. `delay` is delay in milliseconds with default value of 250.

### `::asciiCore::output_JS ?name?;`
It outputs log as JavaScript code. `name` is a name for output JavaScript function with default value of "asciiCore[numbers]"
