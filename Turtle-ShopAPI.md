## **ShopAPI**
_I added a new API to Turtles to let them purchase things from Shops! It uses the selected slot as payment and put the purchased item into the first available slot!_

### **Functions**

#### buy
`buy() -> boolean, err | nil`

_This method attempts to buy from the Shop directly in front of the turtle!_
```lua
local success, err = shop.buy()

if (success) then
    print("You bought from a Shop!")
else
    print("You attempted to buy from a Shop!")
    print("Error: " .. err)
end
```

***

#### buyUp
`buyUp() -> boolean, err | nil`

_This method attempts to buy from the Shop directly above the turtle!_
```lua
local success, err = shop.buyUp()

if (success) then
    print("You bought from a Shop!")
else
    print("You attempted to buy from a Shop!")
    print("Error: " .. err)
end
```

***


#### buyDown
`buyDown() -> boolean, err | nil`

_This method attempts to buy from the Shop directly below the turtle!_
```lua
local success, err = shop.buyDown()

if (success) then
    print("You bought from a Shop!")
else
    print("You attempted to buy from a Shop!")
    print("Error: " .. err)
end
```