# Population Mechanic Mod for Hearts of Iron 4

## Overview
This mod adds a new population management system to HOI4 (version 1.18+) where consumer goods factories are directly tied to population growth and decline. The consumer goods factor no longer just reduces available factories - it now affects your nation's population dynamics.

## Features

### 1. Population Button
- New "Population" button added to the top bar (near Production, Logistics, etc.)
- Opens a dedicated Population Management window

### 2. Population Management Window
Displays:
- **Total Population**: Current total population across all controlled states
- **Weekly Change**: Percentage change in population per week
- **Required CG Factories**: Number of consumer goods factories needed to maintain current population
- **Current CG Factor**: Your current consumer goods allocation percentage
- **Minimum CG Factor**: Base game minimum (cannot be reduced below this)

Controls:
- **Slider**: Adjust consumer goods factor percentage
- **Apply Changes**: Set the new CG factor
- **Reset to Minimum**: Return CG factor to base game minimum

### 3. Population Mechanics

#### How It Works:
- **1 Consumer Goods Factory supports 1,000,000 people**
- If CG Factor > Required: Population grows
- If CG Factor < Required: Population declines
- Growth/decline is applied proportionally to all states based on their current population

#### Growth Rates:
- **Excess CG**: +0.1% per excess factory per week (max +1%/week)
- **Insufficient CG**: -0.2% per deficient factory per week (max -1%/week)

#### State-Level Tracking:
- Each state maintains its own population variable
- Population changes are distributed proportionally across states
- Initial population is based on victory points (more developed states have more population)

### 4. Weekly Updates
- Population is calculated every week via on_action trigger
- Event `population.1` runs weekly for all active countries
- Changes are applied automatically to all controlled states

### 5. Minimum CG Enforcement
- Player cannot set CG factor below the base game requirement
- The minimum is displayed in the Population window
- Slider respects this minimum when applying changes

## Installation

1. Copy the `population_mechanic_mod` folder to your HOI4 mods directory:
   - Windows: `Documents\Paradox Interactive\Hearts of Iron IV\mod\`
   - Linux: `~/.local/share/Paradox Interactive/Hearts of Iron IV/mod/`
   - Mac: `~/Documents/Paradox Interactive/Hearts of Iron IV/mod/`

2. Activate the mod in the HOI4 launcher

3. Start a new game (existing saves may not work properly)

## File Structure

```
population_mechanic_mod/
├── descriptor.mod                          # Mod descriptor
├── common/
│   ├── variables/
│   │   └── 00_population_variables.txt     # Configuration constants
│   ├── scripted_effects/
│   │   └── 00_population_effects.txt       # Reusable effects
│   ├── scripted_triggers/
│   │   └── 00_population_triggers.txt      # Custom triggers
│   └── on_actions/
│       └── 00_population_on_actions.txt    # Event triggers
├── events/
│   └── population_events.txt               # Main event file
├── interface/
│   └── population_gui.gui                  # GUI definitions
└── localisation/
    └── english/
        └── population_l_english.yml        # Text localization
```

## Configuration

Edit `common/variables/00_population_variables.txt` to adjust:
- `@POPULATION_PER_CONSUMER_GOODS_FACTORY`: People per CG factory (default: 1,000,000)
- `@POPULATION_GROWTH_RATE_BASE`: Base growth rate (default: 0.001 = 0.1%)
- `@POPULATION_DECLINE_RATE_BASE`: Base decline rate (default: 0.002 = 0.2%)
- `@MIN_POPULATION_CHANGE_RATE`: Maximum weekly decline (default: -0.01 = -1%)
- `@MAX_POPULATION_CHANGE_RATE`: Maximum weekly growth (default: 0.01 = 1%)

## Technical Details

### Variables Used:
**Country Variables:**
- `total_population`: Sum of all state populations
- `required_cg_factories`: CG factories needed for current population
- `current_cg_factor`: Current CG percentage (0-100)
- `base_consumer_goods_factor`: Minimum allowed CG factor
- `cg_difference`: Difference between current and required CG
- `population_change_rate`: Weekly population change percentage
- `cg_slider_value`: Slider position value

**State Variables:**
- `state_population`: Current population of the state
- `state_population_change_percentage`: Weekly change rate for this state

**State Flags:**
- `population_initialized`: Marks states that have been initialized

### Events:
- `population.1`: Weekly population update (runs every week)
- `population.2`: Initialize population system (runs on game start)

### On_Actions:
- `on_weekly`: Triggers population.1
- `on_startup`: Triggers population.2
- `on_peace_conference_complete`: Reinitializes population system

## Compatibility

- **Version**: Designed for HOI4 1.18.x
- **Multiplayer**: Should work in multiplayer if all players have the mod
- **Other Mods**: May conflict with mods that modify:
  - Consumer goods mechanics
  - Top bar buttons
  - Country/state variables with similar names

## Known Limitations

1. Population is tracked per state, not per province (HOI4's state system)
2. Initial population is estimated based on victory points
3. No integration with manpower pool (separate system)
4. AI uses the same system but doesn't actively manage CG slider

## Troubleshooting

**Mod not appearing in launcher:**
- Ensure `descriptor.mod` is in the correct location
- Check that `supported_version` matches your game version

**Population not updating:**
- Check if `population_system_active` flag is set
- Verify weekly events are firing (check logs)

**GUI not showing:**
- Ensure interface files are properly formatted
- Check for conflicts with other UI mods

## License

This mod is provided as-is for educational and entertainment purposes.
Feel free to modify and distribute with attribution.

## Support

For issues or suggestions, please check the mod files and HOI4 error logs:
- `Documents\Paradox Interactive\Hearts of Iron IV\logs\error.log`
- `Documents\Paradox Interactive\Hearts of Iron IV\logs\game.log`
