# Entry Filter Node

Coming soon...

# Rank Not Node

This node gives you the possibility to modify a value and turn it into a boolean int (0 or 1): 
* if (value >= 1) value = 0
* if (value < 1) value = 0

The main interest is to multiply the multiplicator of an option node by 0 or 1 and thus respectively disable or enable the option.

# Rank And Node

This node have 2 input and 1 output :
* if (inputOne >= 1 && inputTwo >= 1) output = 1
* else output = 0

It work like a basic AND logic gate but consider each value superior to 1 as 1.

# Rank Or Node

This node have 2 input and 1 output :
* if (inputOne >= 1 || inputTwo >= 1) output = 1
* else output = 0

It work like a basic OR logic gate but consider each value superior to 1 as 1.

# Rank Flatten Node

This node basicly cast an int to a boolean int
* if (input >= 1) ouput = 1
* else ouput = 0