## AI Component
The AI Component allow you to transfer contextual information to your Entry and Action nodes.
Moreover it allow you to retrieve the best choosen option using the ChooseOption() method and to execute the linked action with the ExecuteActions(this) method.

```
    public class CubeAIComponent : AbstractAIComponent {
        
        // Your custom references here
        public CubeEntity CubeEntity;
        // End of custom references

        private void Start() {
            InvokeRepeating("ThinkAndAct", 0, 0.1f);
        }

        private void ThinkAndAct() {
            AIOption option = ChooseOption();
            if (option == null) return;
            option.ExecuteActions(this);
        }
        
    }
```
Add the component to any GameObject (prefab or in scene) associated to this AI (an enemy for exemple).

![](https://user-images.githubusercontent.com/19430411/59450649-f5ba7c00-8e09-11e9-94aa-09080200b205.png)

Finally, add your AI Brain to the Utility Ai Brain of your Ai Component.

![](https://user-images.githubusercontent.com/19430411/59450767-3fa36200-8e0a-11e9-88d4-30bc35ba0eb4.png)