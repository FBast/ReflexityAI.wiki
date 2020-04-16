### The documentation is currently being modified to correspond to the new version of the framework

# Unity based Framework

This framework only work with Unity and is currently tested on the 2019.3 version.

# When to use an Utility AI ?

While utility-based systems can be used in many types of games, they are more appropriate in situations where there are a large number of potentially competing actions the AI can take—often with no obvious “right answer.” In those times, the mathematical approach that utility-based systems employ is necessary to ferret out what the most reasonable action to take is. Aside from The Sims, other common areas where utility-based systems are appropriate are in RPGs, RTS, and simulations.

Source : http://intrinsicalgorithm.com/IAonAI/2012/11/ai-architectures-a-culinary-guide-gdmag-article/

![](https://gamasutra.com/db_area/images/blog/271188/apexgametools04.png)

# How to start using xNodeUtilityAI

- Firstly, download the last release and import it into your Unity Project.
- Create a script **MyAIComponent** inheriting from **AbstractAIComponent** and add it to your GameObject.
- Create an **AIBrainGraph** using Unity contextual menu in your Project view.
- Add a **DataReaderNode** to fetch fields and properties from your MyAIComponent.
- Add one or multiple **DataSelectorNode** to select the data from the **DataReaderNode**.
- Add an **UtilityNode** to evuluate the **DataSelectorNode** outputs.
- Add an **OptionNode** to connect the value provided by the **UtilityNode**.
- Add a **DataLauncherNode** or a **DataSetterNode** to launch a method or set a value when the option is selected.
- Play unity and click on the AI in the scene using the Tool > AI Debugger to observe the brain activity.