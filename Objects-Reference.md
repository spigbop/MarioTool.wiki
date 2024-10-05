📂 res://scenes/objects/...

<img src="https://i.imgur.com/sg6Bpqi.png" width="220px" align="left" />

Objects are 2D nodes (usually `RigidBody2D` or `Area2D`) that indicate a moving, active scene in a level. Objects consist mainly of:

* A base script to control the object. (ex: goomba.gd) The collision layer changes for every type of object. The collision mask should contain 1 (Terrain) for most objects to collide with the terrain.
* A `Sprite2D` or `AnimatableSprite2D` node. AI scripts have built-in support for both types.
* A collision shape to collide with the tiles.
* AI node(s) with their respective scripts attached. (ex: patrol_ai)
* `Area2D` node(s) to connect AI signals. (ex: hitbox)

Objects have some shared essential properties to make them work and move:

### Shared Functions

| Function              | Description                                                                                                                                        |
|-----------------------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| enter_spawn_area()    | Called when the object enters the spawn area (the camera) or in simple words should spawn.                                                         |
| exit_spawn_area()     | Called when the object exits the spawn area (the camera) or in simple words should despawn. `queue_free()` should be called for projectiles here.  |
| enter_death_barrier() | Called when the object falls out of bounds towards the bottom of the screen. `queue_free()` should be called for almost every object here.         |
| on_appear()           | **REPLACES** the appear animation when the object spawns out of a block, (brick or ?) generator or alike. Check **DummySpawner** to animate again. |

# Subentries:

- [🧠 "AI"s](#-ais)
- [😈 Enemies](#-enemies) WIP
- [🍄 Powerups](#-powerups)
- [🕹️ Player (Mario & Luigi)](#%EF%B8%8F-player) WIP

---

## 🧠 "AI"s

Object AIs are simple `Node` scripts that make their *parent node* move, die, bounce and more! Simply create a new child node to your object with an AI script and call spawn on the parent node's script.

- [⭐ Generic Defeat AI](#-generic-defeat-ai)
- [🚶 Patrolling AI](#-patrolling-ai)
- [⚽ Bounce AI](#-bounce-ai)
- [🥾 Stompable AI](#-stompable-ai)

### ⭐ Generic Defeat AI
📂 res://scenes/objects/ai/generic_defeat.gd

Removes the object and spawns a fall effect along with a star effect when the object is collided with a killer body. What kills it is customisable.

#### Properties & Variables
| Variable     | Default  | Description                                                                                                                                                                              |
|--------------|----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Hitbox Name  | `hitbox` | Finds the element of type `Area2D` named as this variable. This area is used for receiving damage. Also finds the `shape_offset` from the hitbox. Should be same size with the collider. |
| Fireballable | Yes      | Player thrown fireballs kill this object.                                                                                                                                                |
| Starmanable  | Yes      | Star powerup kills this object. Recommended to always stay enabled.                                                                                                                      |
| Shellable    | Yes      | Thrown shells kill this unit. And yes, shells are shellable.                                                                                                                             |
| Autostart    | No       | Automatically spawns the AI when object is ready. ⚠️ Most enemies don't use this to not get accidentally killed before spawning.                                                         |

#### Functions
| Function                     | Description       |
|------------------------------|-------------------|
| generic_defeat(cause, speed) | Kills the object. |

#### Events
|Function|Description|
|-|-|
|on_death(cause, speed)|Called after death effects are played but before the object is deleted on the parent node. Use `queue_free()` at the end to remove.|

### 🚶 Patrolling AI
📂 res://scenes/objects/ai/patrol.gd

Makes parent move horizontally.

#### Properties & Variables
| Variable         | Default    | Description                                                                                                                                 |
|------------------|------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| Turnbox Name     | `turn`     | Finds the element of type `Area2D` named as this variable. When the area collides the object turns. Best suited on the sides of the object. |
| Hitbox Name      | `hitbox`   | Finds the `shape_offset` from the hitbox. Should be same size with the collider.                                                            |
| Speed            | 1.0        | The speed of the object. `+` Values go right, `-` Values go left                                                                            |
| Flip When Turned | No         | Flips the sprite when turned (ex: koopa troopas)                                                                                            |
| Can Fly          | No         | If enabled, when spawned, the `gravity_scale` of the parent node is not set to `1.0`.                                                       |
| Autostart        | No         | Automatically spawns the AI when object is ready. ⚠️ Most enemies don't use this to stay in air when not yet in the screen.                 |
| shape_offset     | 3.0 pixels | Used to check if the turn is legitimate or not. (Don't change, instead use `Hitbox Name`)                                                   |

#### Functions
| Function | Description              |
|----------|--------------------------|
| spawn()  | Starts the AI process.   |
| turn()   | Turns the object around. |

#### Events
|Function|Description|
|-|-|
|on_turn()|Called on the parent node when the object turns.|

### ⚽ Bounce AI
📂 res://scenes/objects/ai/bounce.gd

Makes things bounce. Fireballs, star powerups and various projectiles all use this ai.

#### Properties & Variables
| Variable           | Default    | Description                                                                                                                            |
|--------------------|------------|----------------------------------------------------------------------------------------------------------------------------------------|
| Bouncebox Name     | `bounce`   | Finds the element of type `Area2D` named as this variable. When the area collides the object bounces. Best suited to cover the object. |
| Speed              | 3.75       | Horizontal speed of the object. `+` Values go right, `-` Values go left                                                                |
| Bounce Speed       | 1.6        | Vertical speed of the object. Only positive values make sense.                                                                         |
| Gravity Multiplier | 0.8        | Intensity of constant downwards force applied to the object.                                                                           |
| Autostart          | No         | Automatically spawns the AI when object is ready. ⚠️ Most enemies don't use this to stay in air when not yet in the screen.            |
| shape_offset       | 3.0 pixels | Used to check if the turn is legitimate or not. (Don't change, instead use `Bouncebox Name`)                                           |

#### Functions
| Function | Description            |
|----------|------------------------|
| spawn()  | Starts the AI process. |

#### Events
| Function          | Description                           |
|-------------------|---------------------------------------|
| on_bounce()       | Called when the object bounces.       |
| on_first_bounce() | Called when the object first bounces. |

### 🥾 Stompable AI
📂 res://scenes/objects/ai/stompable.gd

Checks for generic player contact. Most Mario Bros. enemies respond to stomps, so stomping and player hurting are not separate AIs.

#### Properties & Variables
| Variable    | Default  | Description                                                                                                                                                                |
|-------------|----------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Hitbox Name | `hitbox` | Finds the element of type `Area2D` named as this variable. When the area collides the object sends functions to the parent node. Finds the `shape_offset` from the hitbox. |
| Force Jump  | Yes      | Forces a jump to the stomper when this object is stomped.                                                                                                                  |
| Autostart   | No       | Automatically spawns the AI when object is ready.                                                                                                                          |

#### Functions
| Functions | Description            |
|-----------|------------------------|
| spawn()   | Starts the AI process. |

#### Events
| Functions                             | Description                                                                                                                                                                                                                                                                              |
|---------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| on_stomp()                            | Called on the parent node when the object is stomped (contacted from air) by a `stomper` (a player)                                                                                                                                                                                      |
| on_contact(stomper)                   | Called on the parent node when the object is contacted (except air) with a `stomper` (a player)                                                                                                                                                                                          |
| on_kick(logical_position, is_stomped) | Called when the object is contacted (direction is irrelevant) with a `stomper`. (a player) `logical_position` is the position of the stomper in the last frame. `is_stomped` refers to the player approaching the object from the air. This function is best used with shells and alike. |

---

## 😈 Enemies
📂 res://scenes/objects/enemies/...



---

## 🍄 Powerups
📂 res://scenes/objects/powerups/powerup.gd

Powerups are a special object with a fixed base script. When attached to the object node, it becomes a pickable powerup for the player.

### Properties & Variables
| Variable           | Default         | Description                                                                                                                                                                                   |
|--------------------|-----------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Tier               | 1 `mario_big`   | Tier of the powerup granted to the player. `0` is for `mario_small`, `1` is for `mario_big`, `2` is for `mario_fire`                                                                          |
| Needs Super        | No              | If enabled and mario is small, the powerup will transform into a **Super Mushroom** instead. This works smart, if there already is at least one super mushroom in the scene, this is ignored. |
| Mushrooms In Scene | `<Empty Array>` | Array of all the super mushroom powerups in the current scene.                                                                                                                                |

### Functions
| Functions | Description                                                                                                                                                                                        |
|-----------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| despawn() | Proper way to kill powerups since they don't really work with Generic Defeat AI (I mean you could attach one but it won't act like a powerup lol.) This updates the `mushrooms_in_scene` property. |

---

## 🕹️ Player
📂 res://scenes/objects/player.gd

The player is a special object with a fixed base script. When attached to the object node, it becomes a controllable player.

### Properties & Variables
| Variable             | Default         | Description                                                                                                          |
|----------------------|-----------------|----------------------------------------------------------------------------------------------------------------------|
| speed_mult           | 1.0             | Speed multiplier. Controlled by the running state.                                                                   |
| jump_mult            | 1.0             | Jump strength multiplier. Controlled by the running state.                                                           |
| accel_mult           | 1.0             | Acceleration multiplier. More means the player will reach terminal velocity faster. Controlled by the running state. |
| projectiles          | `<Empty Array>` | Array that contains player thrown projectiles.                                                                       |
| is_throwing          | No              | Is true when the player is in the throwing projectile animation, false otherwise.                                    |
| grounded             | ?               | Is true when the player is on the floor, false when otherwise.                                                       |
| ducking              | No              | Is true when the player is currently ducking, false when otherwise.                                                  |
| iframes              | No              | If true, the player is not able to get hurt (but can die).                                                           |
| freeze               | No              | When enabled, the player cannot move.                                                                                |
| ~~logical_position~~ | x: 0.0, y: 0.0  | Deprecated, use `CollisionLogic.get_logical_position()` instead.                                                     |

### Functions
| Function                             | Description                                                                                                                          |
|--------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|
| hurt()                               | Hurts the player, reverting to a previous powerup state.                                                                             |
| lose_life()                          | Kills the player.                                                                                                                    |
| force_jump()                         | Forces a jump to the player, ignores every condition.                                                                                |
| coin_picker()                        | Plays the coin picking sound. Yes, this is per player.                                                                               |
| powerup_picker(tier)                 | Makes the player pick up the selected powerup. Powering down is **not possible**.                                                    |
| set_powerup(tier)                    | Sets the player powerup state. Powering down is **possible**.                                                                        |
| set_powerup_collisions(powerup_tier) | Small Mario and ducking Mario have smaller hitboxes. A `true` value enables a small hitbox and a `false` value enables a big hitbox. |
| is_running()                         | Returns weather or not the player is running or not.                                                                                 |
