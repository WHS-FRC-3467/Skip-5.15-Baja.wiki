LED subsystem

## **LED Subsystem Priorities**
The LED Subsystem keeps track of the game piece mode (coral or algae), robot state, and the match time.

## **Robot State Priorities**
The order ot robot state priorities is important to keep track of when creating new states as some should override others, per their order in the if and switch statements. In determining states, the set state and sensor inputs are checked to determine what the robot is actively doing. Based on this, the subsystem sets animations and colors for half of the LED strips.
**Whole Robot:**
0. DISABLED_BOTH_OK - If the translation and rotation are ok
1. DISABLED_TRANSLATION_OK
2. DISABLED_ROTATION_OK
3. DISABLED - If neither the translation and rotation are ok
4. AUTONOMOUS
**Operating State:**
5. INTAKING - Robot has begun intaking, waiting for coral
6. FEEDING - Coral has entered the robot and is being positioned
7. CLIMBING
8. CLIMBED
9. SUPER_MOVE - If the superstructure is being moved (If elevator is elevated and either the elevator or arm are not at setpoints)
10. ALIGNING - Robot is auto-aligning
11. HAVE_CORAL - the claw is holding coral
12. ENABLED - None of the above but also enabled
13. NOT_SET - Initial state

## **Game Piece Mode**
Tells the driver via half of the LED strips whether the robot is in coral or algae mode, as button bindings depend on this.
1. CORAL
2. ALGAE
3. NOT_SET

## **MatchTimerState**
Controls the CANdle's LEDs based on the match time
1. OFF - no leds when it is not in teleop
2. TELEOP_BEGIN - first 75 seconds of teleop
3. LAST_60 seconds
4. LAST_20 seconds
5. LAST_10 seconds
6. END - match has ended
