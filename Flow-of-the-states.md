Stats are not states, someone please find a better word.


# States
- Sleep
- What do we do now?
- Measure
- Find target (several)
- Behavior (several)
- Odd behavior

#Flow
1. The character wakes up in the morning and asks the question that bothers us all: "What do we do now?"

2. The guard, represented by the player, announces the daily goal. This is done via the UI.

3. The announcement is translated into a threshold modifier for the world. This is globally shared to all NPCs.

4. Each character goes through all the world stats and decides which is the most important to increase
  1. Each character has a high and a low threshold for each world stat.
  2. If the stat is below the low threshold the character should enter the state that increases it. If there are multiple states below, it will resort to the lowest value. 
  3. If the stat is above the high threshold the character should exit the state that increases it.
  4. The announcement creates a threshold modifier that each character adds to it's own threshold, for the chosen stat for the day. This creates the total threshold.
  5. The priority of the stat is the total NPC threshold subtracted from the global threshold.
  6. The character chooses the activity with the highest priority that has room for him. The values should be ascending based on highest priority mapped to the most depleted value. 

5. The character goes to the designated room. 

6. There is a chance that the character will just start an odd activity (*should we base this on faith -M?)
  1. If this happens there's a chance that it will leave this state back to the decision (*How do we tie this in to the clock? -M)

7. If the room is still available he enters the state.

8. If not decides to do another activity.

9. When the night comes stop what you're doing and go back to sleep.

10. Check a stat to be determined to see if we can allow characters to return or to disappear. 