## **Simple Shop Peripheral**
_With this peripheral, any computer can get information from the Simple Shop such as stock, cost, gains, even who owns it!_

### **Functions**

#### getStockItem
`getStockItem() -> table`

_This method grabs whatever ItemStack is for sale in a Simple Shop, returned as a table with its name, count, and nbt hash_
```lua
local shop = peripheral.find("shop")

local stock = shop.getStockItem()

print("Item for Sale")
print(stock.name .. " at " .. stock.count .. " per purchase!")
```

***

#### getStockAmount
`getStockAmount() -> number`

_This method grabs the amount of stock within a Simple Shop_
```lua
local shop = peripheral.find("shop")

local stock = shop.getStockAmount()

if (stock == 0) then
    print("Out of Stock")
end
```

***

#### getCostItem
`getCostItem() -> table`

_This method grabs whatever ItemStack is put as the price in the Simple Shop, returned as a table with its name, count, and nbt hash_
```lua
local shop = peripheral.find("shop")

local cost = shop.getCostItem()

print("Price: " .. cost.count .. "x " .. cost.name)
```

***

#### getGainsAmount
`getGainsAmount() -> number`

_This method grabs the amount of money within a Simple Shop_
```lua
local shop = peripheral.find("shop")

local gains = shop.getGainsAmount()

if (gains > 0) then
    print("You have money to collect!")
end
```

***

#### getBarItem
`getBarItem() -> table`

_This method grabs whatever StockBarItem is being used to display stock amount, returned as a table with its name, count, and nbt hash_
```lua
local shop = peripheral.find("shop")

local bar = shop.getBarItem()

if not(bar.name == "minecraft:air") then
    print("Im using the " .. bar.name .. " item to display stock!")
end
```

***

#### getOwner
`getOwner() -> string, string | table`

_This method grabs the owner and outputs their display name and UUID as strings_
```lua
local shop = peripheral.find("shop")

local owner, uuid = shop.getOwner()

print("Shop Owner: " .. owner)
print("Owner UUID: " .. uuid)
```