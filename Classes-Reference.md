# MarioTool
📁 res://scenes/main.gd

## Enums
| Enum | Values | Description |
|-|-|-|
| DIRECTION | NORTH, SOUTH, WEST, EAST, PLAYER | PLAYER finds direction that faces the player. |
| DIRECTION_H | WEST, EAST, PLAYER | |
| DIRECTION_V | NORTH, SOUTH, PLAYER | |

## Static Variables
| Variable           | Default | Description                       |
|--------------------|---------|-----------------------------------|
| BUS_MASTER_VOLUME  | 1.0     | Intensity of all music and sound. |
| BUS_MUSIC_VOLUME   | 1.0     | Intensity of the music track.     |
| BUS_SOUND_VOLUME   |         |                                   |
| BUS_AMBIENT_VOLUME |         |                                   |
| CURRENT_LEVEL      |         |                                   |

# CollisionLogic
📁 res://scenes/objects/collision_logic.gd

## Static Functions
| Function | Returns | Description |
|-|-|-|
| get_logical_position(body_rid: <Nil> or RID, body: Node2D) | Vector2 | Returns the logical position (position the last frame) of parameter node. body_rid is optional. |

# DummySpawner
📁 res://scenes/effects/dummy/dummy_spawner.gd

## Static Functions
| Function | Returns | Description |
|-|-|-|
| spawn_from_pipe(self: Variant, scene_path: String or Texture, effect_position: Vector2, already_spawned: bool, direction: MarioTool.DIRECTION, sprite_offset: float, duration: float, callback: <Nil> or Callable) | Vector2 | Animates a pipe warping animation before spawning the scene (already_spawned has to be false) or applying the texture from the scene_path variable. |