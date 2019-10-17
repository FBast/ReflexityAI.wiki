# Simple Entry Node

You can create entry node to provide data to your utility AI, for this you can inherit from SimpleEntryNode and override the ValueProvider method :

```
    public class CurrentHpCountNode : SimpleEntryNode {

        protected override int ValueProvider(AbstractAIComponent context) {
            CubeAIComponent cubeAiComponent = (CubeAIComponent) context;
            return cubeAiComponent.CubeEntity.CurrentHp;
        }
        
    }
```

When your SimpleEntryNode script is created you can instantiate the node using the xNode contextual menu in the graph of you AI Brain.

![](https://user-images.githubusercontent.com/19430411/59451317-775ed980-8e0b-11e9-90e9-4298baa21078.png)

Connect the **Value** output to one of the **X** input of an utility function node.

![](https://user-images.githubusercontent.com/19430411/59451084-eee03900-8e0a-11e9-8b6e-d0d46243fa5c.png)

# Data Entry Node

Coming soon...

# Collection Entry Node

Coming soon...

# Simple Action Node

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

# Data Action Node

Coming soon...