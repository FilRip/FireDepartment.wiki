A file will be saved in "Save" subfolder called : OpenFD_options.json

You can change or activate/desactivate stuff that change the gameplay

    "HeatFactor": 4, <--- Effect(ratio) of fire heat on the heal of fire fighters

    "SmokeFactor": 0.08, <--- Effect(ratio) of smoke on the heal of fire fighters

    "AmbulanceHeal": 12, <--- How many the ambulance heal per seconds (when fire fighters are next to it)

    "ReviveStamina": 0.35, <--- Ratio of heal give back when reanimate fire fighters

    "VehicleFireFactor": 1.5, <--- Ratio of damage that the fire give to vehicles, per seconds

    "AutoAttackRange": 2, <--- Multiply the range where the fire fighters auto attack fire in their view

    "AttackBackOff": 0.5, <--- Ratio that fire fighters get back when fire that is currently attack is too close

    "StaminaLoss": 0.25, <--- Global speed of heal loss by fire fighters (multiply the HeatFactor and SmokeFactor)

    "CarrySpeed": 0.6, <--- Change speed walking when fire fighter carrying body

    "ArrowShiftSpeed": 4.8, <--- When press Shift, multiply the speed of move camera with arrow keys

    "FlameSpeed": 10, <--- Number of frame for animate the fire

    "FlameSpeedVariation": 4, <--- Vary the flame between two of them, by change number of frame to animate fire (random number between 0 and this number)

    "ObjectiveTimeFactor": 2, <--- When objectives have time limit, this will multiply the limit by this number

    "OnlyOneOnLadder": false, <--- Enable/Disable that only one firefighter can use the ladder of vehicle at the same time.
                                   If enabled, the others wait next to ladder until the one on ladder leave it.

    "FireSpreadRadiusFactor": 1, <--- Factor to multiply the range of fire propagation

    "ReanimateFirefighter": false, <--- If enabled, all fire fighters that reanimate others fire fighters.
                                        If disabled, only the medic can reanimate fire fighers. The others just carrying them to the ambulance, like a cilivian

    "EnableDeath": false, <--- Enable/Disable possibility that civilian or firefighters can die

    "ConsciousTime": 300, <--- Seconds that conscious civilian stay before get unconscious

    "DeathTime": 300, <--- Seconds before civilian or fire fighters get die when unconscious

    "DeathFireFactor": 2, <--- Ratio that loss heal for civilian and fire fighters when they are next to a fire

    "DeathFireRange": 0 <--- 0 = disabled. The range, in centimeter that a fire can propagate

    "HoseMaxLength": 15000, <--- Size, in centimeter, of pipe of firefighters

    "SupplyHoseMaxLength": 2000, <--- Size, in centimeter, of pipe to join vehicle to fire hydrant

    "EnableHoses": true, <--- Enable/Disable hoses/pipes
