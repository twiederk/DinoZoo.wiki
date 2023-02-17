# Layers
| Index | Name |
|------:|:-----|
|      1|World |
|      2|Plant |
|      3|Hitbox |

# Scenes

| Scene  | layer & mask | name | comment |
|:-------|:-------------|:-----|:--------|
| Dino   | exists | World | collide with tileset and other dino |
|        | scans  | World |                                     |
| Hitbox | exists | Hitbox|  |
|        | scans  | _     |  |
| Hurtbox| exists | _     |  |
|        | scans  | Hitbox|  `Dino._on_hurtbox_area_entered` receive damage|
| FoodDZ | exists | _     |  |
|        | scans  | Plant |  `DinoState.CHASE, state_chase()` |
| Plant  | exists | Plant |  |
|        | scans  | Hitbox|  `Plant._on_area_entered(), queue_free()` |

