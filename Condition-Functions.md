# Condition Functions
Condition Functions are a way for you to define when a quest action is complete. When you are defining your condition functions you should not be worried about exactly what object is being passed to you. For example, rather than defining a function that checks if the player is at the enemy's location, we should do this:

    questGen.conditionFunctions.checkIfCharIsAtLocation = function(somebody, location) {
        return somebody.location === location;
    }

By defining it this way, somebody could be anybody, not just the player. This allows us to use this one condition function for a variety of situations. We will decide what parameters to send to this function during strategy definition. For more information, see the "strategies" page on the right.