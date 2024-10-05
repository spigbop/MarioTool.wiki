# MarioTool
📁 res://scenes/main.gd

## Enums

| Enum        | Values                           | Description                                                  |
|-------------|----------------------------------|--------------------------------------------------------------|
| DIRECTION   | NORTH, SOUTH, WEST, EAST, PLAYER | PLAYER finds direction that faces the player (if applicable) |
| DIRECTION_H | WEST, EAST, PLAYER               | "                                                            |
| DIRECTION_V | NORTH, SOUTH, PLAYER             | "                                                            |

## Constants

#### Config
| Constant        | Value              | Description                                                                                                           |
|-----------------|--------------------|-----------------------------------------------------------------------------------------------------------------------|
| CONFIG_DEFAULTS | `key: value` Pairs | If no config file is present, these are the values written. Save and load functions also use keys from this variable. |

#### Window
| Constant      | Value | Description                                                                                                 |
|---------------|-------|-------------------------------------------------------------------------------------------------------------|
| MAX_WIN_SCALE | 6     | The maximum window scale multiplier. (2560x2240) *This value can get bottlenecked by the in-game settings.* |
| MIN_WIN_SCALE | 1     | The minimum window scale multiplier. (256x224)                                                              |

#### Game
| Constant       | Value                                       | Description                                                  |
|----------------|---------------------------------------------|--------------------------------------------------------------|
| HUB_LEVEL_PATH | `"res://scenes/game/levels/world_map.tscn"` | The path for the hub level. Regular levels exit to this one. |

## Static Variables

#### Instance
| Variable | Default          | Description                                                      |
|----------|------------------|------------------------------------------------------------------|
| inst     | self (MarioTool) | Current game instance. Not many use cases outside of own script. |

#### Config
| Variable | Default | Description                                                                                                 |
|----------|---------|-------------------------------------------------------------------------------------------------------------|
| config   |         | Returns the config as a [ConfigFile](https://docs.godotengine.org/en/stable/classes/class_configfile.html). |

#### Window
| Variable            | Default | Description                         |
|---------------------|---------|-------------------------------------|
| current_window_size | 2       | Returns the window size multiplier. |
| is_fullscreen       | false   | Returns the fullscreen mode.        |

#### Volume
| Variable      | Default                 | Description                                                                |
|---------------|-------------------------|----------------------------------------------------------------------------|
| master_volume | 1.0                     | READONLY Intensity of the Master audio channel.                            |
| music_volume  | 1.0                     | READONLY Intensity of the Music audio channel.                             |
| sound_volume  | 1.0                     | READONLY Intensity of the Sound Effect audio channel.                      |
| paused_volume | master_volume / 5 (0.2) | READONLY Intensity of the Master audio channel when the game is unfocused. |

#### Level
| Variable              | Default                   | Description                                                                                                   |
| --------------------- | ------------------------- | ------------------------------------------------------------------------------------------------------------- |
| CURRENT_LEVEL         |                           | Current level, world maps are also levels.                                                                    |

## Methods

#### Window
| Function                             | Returns        | Description                                                                                |
|--------------------------------------|----------------|--------------------------------------------------------------------------------------------|
| set_window_size(scale: int)          | -              | Resizes the game window using the 8:7 aspect ratio.                                        |
| toggle_fullscreen()                  | -              | Toggles the fullscreen mode.                                                               |

#### Volume
| Function                       | Returns | Description                                     |
|--------------------------------|---------|-------------------------------------------------|
| set_master_volume(mult: float) | -       | Sets the intensity of the Master audio channel. |
| set_music_volume(mult: float)  | -       | Sets the intensity of the Music audio channel.  |
| set_sound_volume(mult: float)  | -       | Sets the intensity of the Sound audio channel.  |

#### Level
| Function                             | Returns | Description                                          |
|--------------------------------------|---------|------------------------------------------------------|
| load_level_from_path(level_path)     | -       | Loads the level from the given path.                 |
| load_level(level_scene: PackedScene) | -       | Loads the level from the given resource.             |
| dispose_level()                      | -       | Deletes the level scene. Doesn't load the hub level. |
| exit_level()                         | -       | Properly exits the level, loading the hub level.     |
| reset_level()                        | -       | Resets the level scene. Called when the player dies. |

#### Game
| Function          | Returns  | Description                                                                                |
|-------------------|----------|--------------------------------------------------------------------------------------------|
| get_level_base()  | Node2D   | Gets the level properties node of the current loaded level. This node includes the camera. |
| get_main_camera() | Camera2D | Gets the level camera.                                                                     |
| get_music()       | Music    | Gets the music node. Used when playing the player died jingle.                             |
| get_death_timer() | Timer    | Gets the level death timer. Used when waiting for the player died jingle to finish.        |
| get_player()      | Player   | Gets the plumber.                                                                          |

#### Process
| Function          | Returns | Description                                                    |
|-------------------|---------|----------------------------------------------------------------|
| quit_to_desktop() | -       | Proper way to exit the game, saves the config before quitting. |

#### Config
| Function              | Returns        | Description                                                    |
|-----------------------|----------------|----------------------------------------------------------------|
| ~~load_config()~~     | ~~ConfigFile~~ | Loads the config at the start of the game. Use config instead. |
| ~~generate_config()~~ | ~~ConfigFile~~ | Creates the config file with default settings.                 |

# Mathx 
📁 res://scenes/mathex.gd

Adds new math functions.

## Methods
| Function                                            | Returns | Description                                                                                                                       |
|-----------------------------------------------------|---------|-----------------------------------------------------------------------------------------------------------------------------------|
| clampi_cycle(value: int, min_val: int, max_val: int | int     | A clamp function that when the maximum value is reached, returns the minimum value instead, and vice versa. Used to menus.        |
| bool_gate(value: bool, val_tru, val_false)          | Variant | Returns `val_tru` when the given value is true and `val_false` when the given value is false. used to shorten if else statements. |

### Examples

<details>
  <summary><b>Example 1:</b> A node that can go left or right <i>(click to expand)</i></summary>

```
extends Node2D


@export var go_right: bool = true
var x_velocity = 3.5


func _process(delta) -> void:
  position += x_velocity * Mathx.bool_gate(go_right, 1.0, -1.0) * delta

func turn() -> void:
  go_right = not go_right
```

</details>

<details>
  <summary><b>Example 2:</b> Cycle through a collection when the A key is pressed <i>(click to expand)</i></summary>

```
const SELECTION = { "hello", "world", 1, 3.5, true }
var current_selection = 0


func _input(event):
	if event is InputEventKey and event.pressed:
		if event.keycode == KEY_A:
			current_selection = Mathx.clampi_cycle(current_selection + 1, 0, SELECTION.size())
      print(current_selection)
```
</details>

# CollisionLogic
📁 res://scenes/objects/collision_logic.gd

Bundles collision math.

## Methods
| Function                                                     | Returns | Description                                                                                                       |
|--------------------------------------------------------------|---------|-------------------------------------------------------------------------------------------------------------------|
| get_logical_position(body_rid: `<Nil>` or RID, body: Node2D) | Vector2 | Returns the position of parameter node in the previous frame. body_rid is optional. Used for comparing positions. |

# DummySpawner
📁 res://scenes/effects/dummy/dummy_spawner.gd

## Methods
| Function                                                                                                                                                                                                               | Returns | Description                                                                                                                                                                                                                                       |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| spawn_from_pipe(caller: Variant, scene_path: String or Texture, effect_position: Vector2, already_spawned: bool, direction: MarioTool.DIRECTION, sprite_offset: float, duration: float, callback: `<Nil>` or Callable) | Node2D  | Animates a pipe warping animation using the texture from the `scene_path` variable or finding the **sprite** child of given resource path. *Returns the dummy object that is used to animate. Use the `callback` parameter to get the real node.* |

### Examples

<details>
  <summary><b>Example 1:</b> Spawning a goomba using `spawn_from_pipe()` <i>(click to expand)</i></summary>

```gdscript
extends Node2D


# The 'subject' variable is exported, so it can be changed from the editor.
# Let's say it is currently set to a Goomba object.
@export var subject: PackedScene = preload("res://scenes/objects/enemies/goomba.tscn")


# When the node is ready, the game will create a Goomba with the same position as the generator and animate it to appear out of a pipe that is facing north (since no direction is given it will default to north).
func _ready() -> Node2D:
  DummySpawner.spawn_from_pipe(self, subject.resource_path, position)
```

</details>

<details>
  <summary><b>Example 2:</b> Using `spawn_from_pipe()` just for animating <i>(click to expand)</i></summary>

```gdscript
extends Node2D


# This script is a simplified version of the player warp pipe script.
@onready var subject: Player = MarioTool.get_player()

var once: bool = false
@onready spawn_pos: Vector2 = Vector2(position.x, position.y + 16.0)
# Mario will exit out of a position that is 64 pixels away.
@onready destionation: Vector2 = Vector2(position.x + 64.0, position.y)
# Mario enters from top to bottom, appears bottom to top.
enter_towards: MarioTool.DIRECTION = MarioTool.DIRECTION.SOUTH
exit_towards: MarioTool.DIRECTION = MarioTool.DIRECTION.NORTH
var current_texture = null

const MARIO_SPRITE_OFFSET = 0.0
const ANIMATION_DURATION = 0.7


func warp_subject() -> void:
  if not once and subject:
    once = true
    subject.visible = false
    # ⚠️ To not create a clone of mario the 4th variable (already_spawned) has to be 'true'
    current_texture = subject.sprite.sprite_frames.get_frame_texture(subject.animation, subject.frame)
    var dummy = DummySpawner.spawn_from_pipe(self, current_texture, spawn_pos, true, enter_towards, MARIO_SPRITE_OFFSET, ANIMATION_DURATION, warp_reach_destination)
    dummy.get_node("sprite").flip_h = subject.sprite.flip_h

func warp_reach_destination(_this_param_is_always_null) -> void:
  subject.position = destination
  subject.pipe_sound.play()
  var dummy = DummySpawner.spawn_from_pipe(self, current_texture, destination, true, exit_towards, MARIO_SPRITE_OFFSET, ANIMATION_DURATION, warp_finalise)
  dummy.get_node("sprite").flip_h = subject.sprite.flip_h

func warp_finalise(_this_param_is_always_null) -> void:
  subject.visible = true
  # if mario can enter the pipe multiple times once should be set to false
  once = false
```

</details>