The AI Component allow you to transfer contextual information to your Entry and Action nodes.
Moreover it allow you to parameter your AI using the inspector.

To create your own AIComponent you have to inherit from AbstractAIComponent

```
    public class CubeAIComponent : AbstractAIComponent {
        
        // External References
        public CubeEntity CubeEntity;

        private void Awake() {
            CubeEntity = GetComponent<CubeEntity>();
        }
        
    }
```
Add the component to any GameObject (prefab or in scene) associated to this AI (an enemy for exemple).

![](https://user-images.githubusercontent.com/19430411/67008575-14978a80-f0ea-11e9-83fe-287bcef7df25.png)

You can customize the time in second between refresh of the AI brain, the shorter is the most resource intensive.

![](https://user-images.githubusercontent.com/19430411/67008747-8243b680-f0ea-11e9-80e0-e4c7c6c21288.png)

Using the toggle "Always pick the best choice" remove the randomness of the option and can lead to a more predictive AI but easier to design.

![](https://user-images.githubusercontent.com/19430411/67008992-f4b49680-f0ea-11e9-947a-91f90d0adc3b.png)

Finally, add your AI Brain to the Utility Ai Brain of your Ai Component.

![](https://user-images.githubusercontent.com/19430411/67008632-3729a380-f0ea-11e9-89ce-02bd1422b546.png)

As you can see, the graph reference is contained in a List of AIBrain, allowing you to use parallel brains for parallel tasks (like using the turret of a tank and driving the same tank in 2 separate brain)