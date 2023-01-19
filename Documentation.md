### Introduction

YieldPriotization, an integrable system in the form of a object-oriented module that allows developers to easily prioritize, accord, and sort functions to yield as they're intended to; it uses a very fast and light-weight main module that uses basic algorithm to sort these functions according to their set values; due to its object-oriented nature, it is very easy-to-use as it provides both constructors & methods.

![7ef6e9cc86b1cfdc322ff3b815025287905a48c2](https://user-images.githubusercontent.com/79014070/213459462-e5935496-0f13-478c-a001-d6a147ef778f.png)

To explain briefly, you can either have multiple or one functions in a priority position; after a method is called, the program will then start from the first priority over to the very last priority position, which makes it easier to organize how you want to structure your yielding-code.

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