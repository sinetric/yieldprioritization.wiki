# Documentation

### module:AccordPriorities(*priority, function, willYield*)
Arguments:
- *priority: integer*, the given priority for the function (lowest-to-highest)
- *function: any*, the function that will be called 
- *willYield: boolean*, whether the function should yield or not

Description:
- This method is called to set the position of a function in a priority list. If this method is called, the program will make space for the priority provided and assign the function to the set position

Examples:
```lua
module:AccordPriorities(2, function() -- priority 2, last
    print("Hello World!")
end, true)

module:AccordPriorities(1, function() -- priority 1, first
    print("World Hello!")
end, true)


module:StartPriorities() -- World Hello!  -- Hello World!
```
Prints "World Hello!" first, followed by "Hello World!" not too long after.


---

### module:StartPriorities()

Description:
- Runs all the priorities under 'self' or in this case, 'module'
- Runs from the lowest-to-highest order

Examples:
```lua
module:StartPriorities() -- Run all the priorities from the lowest-to-highest order
```