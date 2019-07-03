You can create action node to execute action based on your context, for this you can inherit from ActionEntryNode and override the Execute method :

```
    public class HealNode : SimpleActionNode {

        public override void Execute(AbstractAIComponent context, AIData aiData) {
            CubeAIComponent cubeAiComponent = (CubeAIComponent) context;
            cubeAiComponent.CubeEntity.Heal();
        }
        
    }
```

When your SimpleActionNode script is created you can instantiate the node using the xNode contextual menu in the graph of you AI Brain.

![](https://user-images.githubusercontent.com/19430411/59451651-3915ea00-8e0c-11e9-8200-375c2081291c.png)

Connect the **Linked Option** output to the **Actions** input of an option node, then connect the **Utility Y** output of your utility function node to the **Utilities** input of the same option node.

![](https://user-images.githubusercontent.com/19430411/59451873-c9ecc580-8e0c-11e9-9d70-a4a9ce56ef8d.png)
