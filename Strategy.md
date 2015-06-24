# Strategies
Strategies represent a skeleton-like structure to a quest. With a strategy, you define actions to be taken to complete a quest on a very generic level (ex: goto-kill-reportBack), and the ways in which those actions tie together (ex: goto(enemy.location)-kill(enemy)-reportBack(questGiver)). They tie in to motivations by being the way in which a npc can have a motivation satisfied or fulfilled.

A strategy definition has 3 parts:

1. Name
2. Tag Assignments
3. Actions and their tagged parameters

## Name
Name is simply an identifier you give to a strategy, such as:

    //killEnemy is the name
    questGen.strategies.killEnemy = QUESTIFY.createStrategy(...);

## Tag Assignments
Tag assignments are used to assign parameters to your actions. You do this by passing an array of strings as the first argument to createStrategy(). For a full description of tag assignment and it's options, see the relevant page on the right. Here is a simple example:

    questGen.strategies.killEnemy = QUESTIFY.createStrategy(["[ENEMY]:'enemy'"], {...});

[ENEMY] tells Questify to select an object from the ENEMY array of the object you pass in to generateQuest(). 'enemy' is the tag that the object is assigned to.

## Actions and Tagged Parameters
Those tags are then used when defining the actions for this strategy and their parameters:

    questGen.strategies.killEnemy = QUESTIFY.createStrategy(["[ENEMY]:'enemy'"], 
        [{action: 'goto', actionArgs = [['pc', 'enemy:location']]},
         {action: 'kill', actionArgs = [['pc', 'enemy:location'], ['enemy']]},
         {action: 'report', actionArgs = [['pc', 'giver:location'], ['giver', 'enemy']]}]);

Here, we only had to define one tag: enemy. Questify automatically defines 3 tags, 2 of which are used here: pc (player character), giver (the quest giver), start (the location where the quest started).
 