# Tag Assignment
Tag Assignments are the key feature behind the Questify system. They are what allow you to procedurally define quests with a decent level of organization and reusability. Tags are defined in the first argument to the createStartegy function as an array of strings. These strings need to be formatted in such a way to explain to Questify your intentions. While defining tags, there are three tag formats to know:

1. Array Selection: [name] tells Questify to randomly select an object from the name array
2. Tag Assignment: 'name' tells Questify to assign a randomly selected object the tag of 'name'. Must follow an array selections
3. Property: name tells Questify to access the name property of the preceding object.

For example, selecting a random object from the locations array, tagging it as home, and then accessing its owner property would be written as [locations]:'home':owner. Notice that colons are used to separate each piece of the tag definition. With this knowledge, let's define some tags on a dummy strategy without any actions:

    questGen.strategies.dummy = QUESTIFY.createStrategy(["[locations]:'home'", "[npcs]:'storeOwner'"], {});

This would give us two tags, home and storeOwner. home would be connected to a random object selected from the locations array. storeOwner would be connected to a random object selected from the npcs array. At this point, we should only define tags. Property access is irrelevant at this point unless we do something such as this:

    QUESTIFY.createStrategy(["[storeOwners]:'storeOwner':store:[inventory]:'item'"], {});

This would define two tags: storeOwner and item. item would be a randomly selected object from the inventory array of the store property of the storeOwner that was randomly selected from the storeOwners array.

What this system allows us to do is easily define actions for this strategy, using the tags we just defined. Here is a full example of a killEnemy strategy using the defined enemy tag:

    questGen.strategies.killEnemy = QUESTIFY.createStrategy(["[ENEMY]:'enemy'"], 
        [{action: 'goto', actionArgs = [['pc', 'enemy:location']]},
         {action: 'kill', actionArgs = [['pc', 'enemy:location'], ['enemy']]},
         {action: 'report', actionArgs = [['pc', 'giver:location'], ['giver', 'enemy']]}]);