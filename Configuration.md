## Configuration File

A server-side configuration file has been available since Version 1.4.x+ called `lunchbox_config.json` and contains the following values.

### minimum_satiety

Minimum satiety that the player has before the lunchbox auto-eats.

**Default**: `15.0`

**Minimum**: `15.0` // 1% of maximum default satiety

**Maximum**: `1350.0` // 90% of maximum default satiety

### minimum_thirst

Minimum thirst that the player has before the lunchbox auto-drinks - `Hydrate or Diedrate` compatibility

**Default**: `15.0`

**Minimum**: `15.0` // 1% of maximum default hydration

**Maximum**: `1350.0` // 90% of maximum default hydration

> [!WARNING] 
> If `minimum_satiety` and `minimum_thirst` are too high you may have extra consumption of items or satiety and hydration not completely filling up.

### cooler_autoeat_enabled

Whether the cooler auto-eats or not. For people who want perish rate multipliers without auto-eating.

**Default**: `true`

### temporal_backpack_autoeat_enabled

Whether the temporal backpack auto-eats or not. For people who want perish rate multipliers without auto-eating.

**Default**: `true`

### enable_logger

Whether to log our debug messages or not. Added in 2.0.0.

**Default**: `false`

> [!NOTE]  
> The log messages are very noisy and are intended to help with debugging issues. This should only be turned on to help diagnose problems such as lunchboxes failing to auto-eat, spoilage rates not being applied, etc. Log messages will be placed in server-debug.txt