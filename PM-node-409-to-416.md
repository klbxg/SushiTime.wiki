- Implement Grid class
    - creature initialization: 
        avoid match-3 tiles in initialization
    - Swap detection: 
        detect all swap possibilities in the grid of creatures
    - hole detection: 
        when match removes detect the holes in the grid and save it into a NSSet
    - new creature detection: 
        when there are holes detect where to add the new creature and how many creatures need to be add in each row