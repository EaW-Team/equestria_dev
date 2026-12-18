# Grand Doctrines

**Grand doctrines** are at the root of each doctrine *Folder*. The player can choose any available grand doctrine for that folder and activate it by paying an XP cost. Activating a grand doctrine gives immediate effects, like unit stat bonuses or unlocking tactics. Also, activating a grand doctrine makes available its corresponding *Subdoctrine Tracks*. For each track, the grand doctrine has a **Milestone** which is additional reward for completing that track.

## Script Examples

```
mobile_warfare = {
    folder = land   # Refers to the script name of a folder
    name = GRAND_DOCTRINE_MOBILE_WARFARE   # Loc key
    description = GRAND_DOCTRINE_MOBILE_WARFARE_DESC   # Bindable loc
    icon = GFX_mobile_warfare_medium  # Refers to the script name of an icon
    available = yes # Trigger that determines whether the doctrine can be selected
    visible = yes # Trigger that determines whether the doctrine is shown in the list at all

    xp_cost = 100
    xp_type = army   # army, navy or air

    ai_will_do = { }

    tracks = {   # Refer to script names of tracks
        infantry
        artillery_support
        armor
        operations
    }
    
    max_track_rows = 2 # Optional: unlimited by default
    max_track_columns = 2 # Optional: unlimited by default

    # ACTIVATION EFFECTS - SEE BELOW

    milestones = {   # NOTE: milestones are in the same order as the tracks
        {
            # ACTIVATION EFFECTS - SEE BELOW
        }
        {
            # ACTIVATION EFFECTS - SEE BELOW
        }
        {
            # ACTIVATION EFFECTS - SEE BELOW
        }
        {
            # ACTIVATION EFFECTS - SEE BELOW
        }
    }
}
```

## Scripting Activation Effects

Grand Doctrines, Milestones, Subdoctrines and Rewards all support scripting the following things as "activation effects":

### Country-level modifiers:
```
planning_speed = 0.4
army_speed_factor = 0.10
```

If you prefer, the Modifiers can also be scripted in an explicit block, like so:
```
modifiers = {
    planning_speed = 0.4
    army_speed_factor = 0.10
}
```

### Enabling tactics:
```
enable_tactic = tactic_unexpected_thrust # Or any other tactic
enable_tactic = tactic_elastic_defense
```

### Add unit stat bonuses:
```
category_tanks = {
    max_organisation = 1
}
armored_car = {
    max_organisation = 2
}
```

Sub-unit HP is `( equipment HP * ( 1 + max_strength ) + max_strength ) * ( 1 + max_strength_factor )`.
Use `max_strength` for a flat HP bonus and `max_strength_factor` for a percentage bonus:
```
engineer = {
    max_strength = 0.25         # +0.25 HP
}
category_light_infantry = {
    max_strength_factor = 0.15  # +15% HP
}
```
`max_strength_factor` only works on sub-unit bonuses like these (doctrines, technologies, `add_unit_bonus`, unit definitions). It is not supported, and reports a load error, in:
- equipment definitions, including `duplicate_archetypes` transforms
- equipment modules and upgrades
- MIO traits and policies
- `equipment_bonus` blocks (ideas, doctrines, special projects, `add_equipment_bonus` etc.)
- `battalion_mult`

It is also not supported for railway guns, where it has no effect.

### Add equipment bonuses:

(Note: use this instead of the add_equipment_bonus effect, since the effect will not remove the bonus if the doctrine is changed)
```
equipment_bonus = {
    capital_ship = {
        naval_range = 0.10
        instant = yes
    }
}
```

### Any scripted effects:
```
effect = { 
    add_tech_bonus = {
        bonus = 0.5
        uses = 1
        category = cat_light_armor
        name = [GRAND_DOCTRINE_NAME_LOC_KEY]
    }
}
```
