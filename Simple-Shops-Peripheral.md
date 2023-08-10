## Simple Shop Peripheral
With this peripheral, any computer can get information from the Simple Shop such as stock, cost, gains, even who owns it!

### Functions
#### getStockItem
```lua
getStockItem() -> table
```
This method grabs whatever ItemStack is for sale in a Simple Shop, returned as a table with its name, count, and nbt hash
```lua
local shop = peripheral.find("shop")

local stock = shop.getStockItem()

print("Item for Sale")
print(stock.name .. " at " .. stock.count .. " per purchase!")
```