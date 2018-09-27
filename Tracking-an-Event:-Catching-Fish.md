# Tracking an Event #1: catching fish
A user action can take a tortured path through an app. Tim hopes that following an event through code will help the reader understand what's going on. 

We'll look at `fish` and what happens when the user clicks the button for catching fish.

## The setup
The button is in the html, like this:
```
    <span id="catchManualSpan">
        <label id="fishQuantityLabel" for="howManyFish">xxx HOW MANY xxx</label>
        <input type="number" id="howManyFish">
        <button id="catchButton" onclick="fish.userActions.catchFish()"> xxx CATCH xxx</button>
    </span>
```
The label and the button title will have been replaced in the appropriate language. 
So when the user clicks on the button, it calls `fish.userActions.catchFish()`.

## fish.userActions.catchFish()
This is in `fish.userActions.js`. An abbreviated version of the function looks like this:
```
    catchFish: async function () {

        let tSought = Number($("#howManyFish").val()); // get how many from the text box
        $("#catchButton").hide();       //  hide immediately after pressing the button

        if (fish.readyToCatch()) { // [1]
            fish.state.playerState = fish.constants.kSellingString;     //  set the player state to selling [2]
            const tCatchModelResult = await fish.model.catchFish(tSought);  // [3]
            await fish.phpConnector.newCatchRecord(tCatchModelResult);  //  [4]
            await fish.CODAPConnector.addSingleFishItemInCODAP(tCatchModelResult);  //  [5]

            fish.state.currentTurnResult = tCatchModelResult; [6]
        } 
    },
```
1. This should never evaluate to false, so we will ignore it for now
2. We maintain some variables about the "player state" and the "game state" to determine what's possible at 
any given time. We have been fishing; now we're selling. The `.ui` methods will use this to keep the **catch** button invisible.
3. The model takes the number we want to catch, `tSought`, and makes an object `tCatchModelResult` containing useful things. More on that soon.
4. We store values from that result in the database; `phpConnector.newCatchRecord()` is in charge of that.
5. Likewise we store results in CODAP, using `CODAPConnector.addSingleFishItemInCODAP()`
6. Finally, we store the result object as the most recent result; we can use that for other purposes.

## fish.model.catchFish(tSought)
Again, an abbreviated listing of the function. This is in `fishModel.js`:
```
    catchFish: async function (iSought) {
        const tGame = await fish.phpConnector.getGameData();  // [1]

        try {
            // limit our catch to what we can see [2]

            let tMaxPossibleCatch = iSought;
            let tPop = Number(tGame['population']);          
            const   tVisible = Math.round(fish.game.visibleProbability * tPop);
            if (tMaxPossibleCatch > tVisible) { tMaxPossibleCatch = tVisible;}

            //  now calculate how many we caught

            let tCaught = 0;
            if (fish.game.binomialProbabilityModel) { // [3]
                for (let i = 0; i < tVisible; i++) {
                    if (Math.random() < fish.game.catchProbability) {
                        tCaught++;
                    }
                }
            } else {
                tCaught = Math.round(fish.game.catchProbability * tVisible);
            }
            if (tCaught > tMaxPossibleCatch) { tCaught = tMaxPossibleCatch; } // [4]
            let tExpenses = fish.game.overhead;

            return {    // [5]
                sought: iSought,
                visible: tVisible,
                caught: tCaught,
                expenses: tExpenses
            };
        } catch (msg) {
            console.log('model catch fish error: ', msg);
        }
    },
```
1. We need the true population of fish to do our calculations. So we go to the database (via `phpConnector`) to find out. 
2. This section limits the maximum catch to what we can see. That number, `tVisible`, is a fraction of the population. In fact, the relevant number, `visibleProbability`, is about 0.5; it's set in `fishGameConfigurations.js`. 
3. Some configurations (levels) use a binomial probability model to determine how many you can see (which I have excised) or how many you actually catch. The relevant rate, `catchProbability`, is between 0.6 and 1.0.
4. Just in case, we should check this and cap the result at the maximum we computed earlier.
5. This is the object we return to the method in `userAction`; it will be transmitted to php for insertion into the database, and to `CODAPconnector` for insertion into the CODAP data table.
