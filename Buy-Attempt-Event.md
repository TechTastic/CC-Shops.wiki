## **Buy Attempt Event**
_This event is fired when a player or a turtle attempt to purchase from a connected Shop! This is done through the Simple Shop Peripheral!_

### buy_attempt
**Values:**
1. `name: string` _The name of the player or the label of the Turtle who attempted the purchase_
2. `currency: table` _The item used as currency in the purchase_
3. `creative: boolean` _If the Shop was Creative or not_
4. `success: boolean` _If the purchase was successful or not_
```lua
local event, name, currency, creative, success = os.pullEvent("buy_attempt")

local successString = "successful"
if not(success) then
    successString = "unsuccessful"
end

print(name .. " attempted to purchase using " .. currency.name .. " from a Shop that is " .. creative .. " and was " .. successString)
```