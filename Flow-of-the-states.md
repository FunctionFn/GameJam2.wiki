Stats are not states, someone please find a better word.

# States
- Sleep
- What do we do now?
- Measure
- Find target (several)
- Behavior (several)
- Odd behavior

#Flow
1. The character wakes up in the morning and ask the question that bothers us all: "What do we do now?"
2. The guard announces the daily goal
3. The announcement is translated into a threshold modifier for the world
4. Each character goes through all the world stats and decides which is the most important to increase
  1. Each character have a high and a low threshold for each world stat
  2. If the stat is below the low threshold the character should enter the state that increases it
  3. If the stat is above the high threshold the character should exit the state that increases it
  4. The announcement creates a threshold modifier that each character adds to it's own threshold, creating a total threshold
  5. The priority of the stat is the difference between the total low threshold for a stat and the world stat
  6. The character chooses the activity with the highest priority that have room for him
5. The character goes to the designated room
6. There is a chance that the character will just start an odd activity
  1. If this happens there's a chance that it will leave this state back to the decision
7. If the room is still available he enters the state
10. If not decide for another activity.
11. If the night comes stop what you're doing and go back to sleep