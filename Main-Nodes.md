# Utility Node

This node translate every values provided to the input into an utility value (a float between 0 and 1). 

The **Min X** and **Max X** inputs gives the minimum and maximum values ​​of x, **X** input is the more important data which is calculate into an utility value using the function curve and provided by the **Utility Y** output.

![](https://user-images.githubusercontent.com/19430411/59452938-1e914000-8e0f-11e9-86b3-6d68ba38ed7c.png)

Of course you can use fixed values using the **Min X**, **Max X**, or **X** inputfields.

You can also choose the function curve to use in order to obtain the utility value you want, for that you only have to click on the function curve image.

![](https://user-images.githubusercontent.com/19430411/80952425-f11ffd00-8df9-11ea-8748-3f7a5ceb8818.png)

And click on the desired curve.

![](https://user-images.githubusercontent.com/19430411/67012018-f1240e00-f0f0-11e9-8bc6-0a675e3f2625.png)

For more convenience, an array of curve is provided, use the gear wheel to access it.

![](https://user-images.githubusercontent.com/19430411/67012074-0c8f1900-f0f1-11e9-9af2-816951b6a605.png)

Each curve has a reverse curve which can be use to invert the utility result.

![](https://user-images.githubusercontent.com/19430411/67012225-51b34b00-f0f1-11e9-9051-675d30cc4012.png)

The Max Rank and Min Rank fields scale the output (e.g. an utility of 0.1, a min rank of 0 and a max rank of 10 will output a value of 1), you can setup different values for different utility to improve the considerations meaning.

![](https://user-images.githubusercontent.com/19430411/80953207-5c1e0380-8dfb-11ea-8fa7-925e495014cb.png)

# Option Node

The option node is the main node of a decision, it is connected to one or more utilities, have an utility merge parameter, a rank value (using multiplier and bonus), one or more linked actions and a collection index controller.

![](https://user-images.githubusercontent.com/19430411/80952393-e36a7780-8df9-11ea-968f-ba7fb4599303.png)

To get into the details :
* The Utilities port connect the utility node and provide the final utility value of the considerations.
* The Utility merge allow you to parameter how the merge should be done, using average value, min or max.
* The Multiplier port allow you to sort the rank of the option and therefore to modify the final weight value, you can connect rank nodes or directly entry node to provide a multiplier. If this multiplier is equal to 0 then the option will be ignored.
* The Bonus port allow you to increase or decrease the rank of the option, to promote or disadvantage the probability of an option.
* The Action port allow you to connect which action will be triggered when this option will be selected.
* The Data Iterator Node port need to be connected to the Data Iterator Node (if existing) in order to iterate on each of the entries.
* The Description field is used to debug the option in the AI Debugger.

# Converter Node

The converter node allow you to convert bool value to int value

![](https://user-images.githubusercontent.com/19430411/79466068-5e5f2000-7ffc-11ea-9028-a0e6d6310b15.png)

This node is mainly used to convert value into bonus or multiplier.