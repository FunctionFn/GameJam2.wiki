/*
 * MEASURE
 *
 * Concept is that NPCs each have a threshold
 * which is added to world threshold and
 * decision is made based on ordering of an array
 * in priority queue. If most necessary action cannot
 * be activated for some reason, go to second before
 * animating.
 */

//PseudoCode

// currentHunger = npcHunger + globalHunger
// currentHealth = npcHealth + globalHealth
// currentEntertainment = npcEntertainment + globalEntertainment
// currentComfort = npcComfort + worldComfort
// currentMeds = npcComfort + worldComfort
// currentFaith = npcFaith + worldFaith

// decisionArray.add(currentHunger)
// decisionArray.add(currentHealth)
// decisionArray.add(currentEntertainment)
// decisionArray.add(currentComfort)
// decisionArray.add(medsThreshold)
// decisionArray.add(faithThreshold)

// decisionArray.sort(ascending)
