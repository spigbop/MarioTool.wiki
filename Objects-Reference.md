Entries:

- [🧠 "AI"s](#-ais)
- [😈 Enemies](#-enemies) WIP
- [🍄 Powerups](#-powerups) WIP
- [🕹️ Player (Mario & Luigi)](#%EF%B8%8F-player) WIP

---

---

## 🧠 "AI"s

Object AIs are simple `Node` scripts that make their *parent node* move, die, bounce and much more! Simply create a new child node to your object with an AI script and call spawn on the parent node's script.

- [⭐ Generic Defeat AI](#-generic-defeat-ai)
- [🚶 Patrolling AI](#-patrolling-ai)
- [⚽ Bounce AI](#-bounce-ai)
- [🥾 Stompable AI](#-stompable-ai) WIP

---

### ⭐ Generic Defeat AI
📂 res://scenes/objects/ai/generic_defeat.gd

Removes the object and spawns a fall effect along with a star effect when the object is collided with a killer body. What kills it is customisable.

#### Properties & Variables
|Variable|Default|Description|
|-|-|-|
|Hitbox Name|`hitbox`|Finds the `shape_offset` from the hitbox. Should be same size with the collider.|
|Fireballable|Yes|Player thrown fireballs kill this object.|
|Starman|Yes|Star powerup kills this object. Recommended to always stay enabled.|
|Shellable|Yes|Thrown shells kill this unit. And yes, shells are shellable.|
|Autostart|No|Automatically spawns the AI when object is ready. ⚠️ Most enemies don't use this to not get accidentally killed before spawning.|

#### Functions
|Function|Description|
|-|-|
|generic_defeat(cause, speed)|Kills the object.|

#### Events
|Function|Description|
|-|-|
|on_death(cause, speed)|Called after death effects are played but before the object is deleted. Use `queue_free()` at the end to remove.|

---

### 🚶 Patrolling AI
📂 res://scenes/objects/ai/patrol.gd

Makes parent move horizontally.

#### Properties & Variables
|Variable|Default|Description|
|-|-|-|
|Turnbox Name|`turn`|Finds the element of type `Area2D` named as this variable. When the area collides the object turns. Best suited on the sides of the object.|
|Hitbox Name|`hitbox`|Finds the `shape_offset` from the hitbox. Should be same size with the collider.|
|Speed|1.0|Change current_speed if changing from code. `+` Values go right, `-` Values go left|
|Flip When Turned|No|Flips the sprite when turned (ex: koopa troopas)|
|Autostart|No|Automatically spawns the AI when object is ready. ⚠️ Most enemies don't use this to stay in air when not yet in the screen.|
|shape_offset|3.0 pixels|Used to check if the turn is legitimate or not.|
|current_speed|-|Change this to change speed in code.|

#### Functions
|Function|Description|
|-|-|
|spawn()|Starts the AI process.|
|turn()|Turns the object around.|

#### Events
|Function|Description|
|-|-|
|on_turn()|Called when the object turns|

---

### ⚽ Bounce AI
📂 res://scenes/objects/ai/bounce.gd

#### Properties & Variables
|Variable|Default|Description|
|-|-|-|
|Bouncebox Name|`bounce`|Finds the element of type `Area2D` named as this variable. When the area collides the object bounces. Best suited to cover the object.|

#### Events
|Function|Description|
|-|-|
|on_bounce()|Called when the object bounces.|

---

---

## 🕹️ Player
📂 res://scenes/objects/player.gd

### Signals

|Name|Description|
|--------|--------|
|just_ran_or_fired|Called when the player presses the RUN/FIRE action.|
|just_jumped|Called when the player presses the JUMP action.|
|just_ducked|Called when the player presses the DOWN action.|
|just_got_up|Called when the player releases the DOWN action.|
|got_hit|Called when the player recieves damage.|
|powered_up|Called when the player powerups up. This does not include same powerup grabs|
