# Color Cycle Light Effect for Home Assistant

A highly optimized Home Assistant blueprint script that creates smooth, customizable color cycling effects for RGB lights with random transition and stay times.

## Features

- **12 Color Slots**: Configure up to 12 different colors in your cycle
- **Individual Timing Control**: Set min/max transition and stay times for each color
- **Brightness Control**: Configure brightness level for each color independently
- **Bidirectional Cycling**: Cycle forward or backward through your color list
- **Smart Exit Detection**: Automatically stops when light state is manually changed
- **Light Group Support**: Works with individual lights or light groups
- **Performance Optimized**: Minimal CPU overhead with pre-calculated values and efficient templates

## Installation

### Method 1: Import via URL

1. In Home Assistant, navigate to **Settings** → **Blueprints**
2. Click the **Import Blueprint** button
3. Paste this URL:
   ```
   https://github.com/flonou/Color-cycle-light-effect/blob/main/color_cycle_light_effect_with_random_times.yaml
   ```
4. Click **Preview** and then **Import**

### Method 2: Manual Installation

1. Download the `color_cycle_light_effect_with_random_times.yaml` file
2. Copy it to your Home Assistant configuration directory:
   ```
   /config/blueprints/script/color_cycle_light_effect_with_random_times.yaml
   ```
3. Restart Home Assistant or reload scripts

## Configuration

### Basic Setup

1. Go to **Settings** → **Automations & Scenes** → **Scripts**
2. Click **+ Create Script** → **Use Blueprint**
3. Select **Color cycle light effect (Optimized)**
4. Configure your light and colors

### Parameters

#### Light Selection
- **Light**: Choose the light entity or light group to apply the effect to

#### For Each Color (1-12)
- **Color**: RGB color value (set to black [0,0,0] to skip this slot)
- **Brightness**: Target brightness (0-254)
- **Minimum Transition Time**: Shortest time to transition to this color
- **Maximum Transition Time**: Longest time to transition to this color
- **Minimum Stay Time**: Shortest time to remain at this color
- **Maximum Stay Time**: Longest time to remain at this color

#### Runtime Parameters
When calling the script, you can specify:
- **decrement**: Set to `true` to cycle backwards, `false` to cycle forward

## Usage Examples

### Example 1: Smooth Rainbow Effect

Configure colors as rainbow sequence:
- Color 1: Red [255, 0, 0]
- Color 2: Orange [255, 127, 0]
- Color 3: Yellow [255, 255, 0]
- Color 4: Green [0, 255, 0]
- Color 5: Blue [0, 0, 255]
- Color 6: Indigo [75, 0, 130]
- Color 7: Violet [148, 0, 211]

Set all:
- Min Transition Time: 3 seconds
- Max Transition Time: 5 seconds
- Min Stay Time: 2 seconds
- Max Stay Time: 4 seconds

### Example 2: Campfire Effect

Configure warm colors:
- Color 1: Deep Orange [255, 69, 0] @ Brightness 180
- Color 2: Orange Red [255, 99, 71] @ Brightness 220
- Color 3: Dark Orange [255, 140, 0] @ Brightness 200

Set all:
- Min Transition Time: 0.5 seconds
- Max Transition Time: 1.5 seconds
- Min Stay Time: 0.3 seconds
- Max Stay Time: 1 second

### Example 3: Slow Ambient Lighting

Configure calming colors:
- Color 1: Soft Blue [135, 206, 250]
- Color 2: Lavender [230, 230, 250]
- Color 3: Light Pink [255, 182, 193]

Set all:
- Min Transition Time: 10 seconds
- Max Transition Time: 15 seconds
- Min Stay Time: 20 seconds
- Max Stay Time: 30 seconds

### Calling the Script

#### From Automations
```yaml
service: script.my_color_cycle_script
data:
  decrement: false
```

#### From Developer Tools
```yaml
service: script.my_color_cycle_script
data:
  decrement: false
target:
  entity_id: script.my_color_cycle_script
```

#### Stopping the Effect
Simply change the light manually (turn it off, change color, or adjust brightness) and the script will automatically detect the change and stop.

## Performance Optimizations

This blueprint has been optimized for minimal Home Assistant CPU usage:

### Pre-calculated Time Values
All time durations are converted to seconds once at initialization instead of being recalculated on every iteration. This eliminates expensive repeated calculations.

### Efficient State Reads
Light state attributes (RGB color and brightness) are read in a single pass, reducing database queries and state machine overhead.

### Streamlined Templates
- Uses built-in Jinja2 filters like `reject()` instead of manual loops
- Simplified conditional logic with early exit evaluation
- Cached computed values for lights_to_change list

### Smart Exit Detection
The script monitors for external changes and exits immediately when detected, preventing unnecessary cycles.

## Troubleshooting

### Script doesn't start
- Ensure the light entity is available and turned on
- Check that at least one color is configured (not black)
- Verify the script mode is set to `single`

### Colors don't match expectations
- Some lights may not support the exact RGB values requested
- Check your light's color capabilities in Home Assistant
- The script uses the light's actual reported color after transition

### Script stops unexpectedly
- This is normal behavior when the light is manually controlled
- The script detects external changes and stops gracefully
- To restart, call the script service again

### Performance issues
- If you experience issues with older hardware, try:
  - Reducing the number of active colors
  - Increasing minimum transition/stay times
  - Using fewer lights in the group

## Technical Details

- **Domain**: Script
- **Mode**: Single (prevents multiple simultaneous runs)
- **Template Engine**: Jinja2
- **Minimum Home Assistant Version**: 2023.1 or later (recommended)

## Credits

- Original concept: [nwithan8's ZHA Cycle Color script](https://community.home-assistant.io/t/zha-cycle-color-for-light-entity/592956)
- Performance optimizations: Claude AI
- Maintained by: flonou

## License

This project is open source. See the [LICENSE](LICENSE) file for details.

## Contributing

Contributions are welcome! Please feel free to submit issues or pull requests.

## Changelog

### Version 2.0 (Current - Optimized)
- Pre-calculated time conversions for better performance
- Simplified template processing
- Combined state reads to reduce overhead
- Streamlined exit condition logic
- Updated documentation

### Version 1.0
- Initial release with 12 color support
- Random transition and stay times
- Brightness control per color
- Bidirectional cycling
