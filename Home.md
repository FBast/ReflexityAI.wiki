# How to start using xNodeUtilityAI

- Firstly, download the last release and import it into your Unity Project.
- Create a script **MyAIBrain** inheriting from AbstractAIBrain.
- Create a script **MyAIComponent** inheriting from **AbstractAIComponent** and add it to your GameObject.
- Create scripts inheriting from **SimpleActionNode**, **SimpleEntryNode** or **CollectionEntryNode**.
- Create a **MyAIBrain** using Unity ScriptableObject contextual menu.
- Add your custom nodes on the Node graph with **UtilityNode** and **OptionNode**.
- ...
- Make profit !

***

## AI Brain
The AI Brain allow you to create a graph to link into your AI Component.

```
    [Serializable, CreateAssetMenu(fileName = "CubeAIBrain", menuName = "AI/CubeAIBrain")]
    public class CubeAIBrain : AbstractAIBrain {}
```

When your AI Brain script is created just use the Unity contextual menu to instantiate it
![](https://user-images.githubusercontent.com/19430411/59450258-1df5ab00-8e09-11e9-95f4-e3f31f3b4296.jpg)
Double click on the new file and you will access to the xNode graph window

***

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

Finally, add your AI Brain to the Utility Ai Brain of your component
![](https://user-images.githubusercontent.com/19430411/59450767-3fa36200-8e0a-11e9-88d4-30bc35ba0eb4.png)

***

## Simple Entry Nodes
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

Connect the "Value" output to one of the "X" input of an utility node.
![](https://user-images.githubusercontent.com/19430411/59451084-eee03900-8e0a-11e9-8b6e-d0d46243fa5c.png)

***

## Simple Action Nodes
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

Connect the "Linked Option" output to the "Actions" input of an option node, then connect the utility "Utility Y" to the "Utilities" input of the same option node.
![](https://user-images.githubusercontent.com/19430411/59451873-c9ecc580-8e0c-11e9-9d70-a4a9ce56ef8d.png)

### More will follow on how to create custom nodes...

### Thanks to
* [Siccity xNode Framework](https://github.com/Siccity/xNode)