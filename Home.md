# How to start using xNodeUtilityAI

- Firstly, download the last release and import it into your Unity Project.
- Create a script **MyAIBrain **inheriting from AbstractAIBrain.
- Create a script **MyAIComponent **inheriting from **AbstractAIComponent **and add it to your GameObject.
- Create scripts inheriting from **SimpleActionNode**, **SimpleEntryNode **or **CollectionEntryNode**.
- Create a **MyAIBrain **using Unity ScriptableObject contextual menu.
- Add your custom nodes on the Node graph with **UtilityNode **and **OptionNode**.
- ...
- Make profit !

## AI Brain
The AI Brain allow you to create a graph to link into your AI Component.

```
    [Serializable, CreateAssetMenu(fileName = "CubeAIBrain", menuName = "AI/CubeAIBrain")]
    public class CubeAIBrain : AbstractAIBrain {}
```

## AI Component
The AI Component allow you to transfer contextual information to your Entry and Action nodes.
Moreover it allow you to retrieve the best choosen option using the ChooseOption() method and to execute the linked action with the ExecuteActions(this) method.

```
    public class MyAIComponent : AbstractAIComponent {
        
        // External References here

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

## The Entry Nodes
You can create entry node to provide data to your utility AI, for this just inherit from SimpleEntryNode and override the ValueProvider method :

```
        protected override int ValueProvider(AbstractAIComponent context) {
            CubeAIComponent cubeAiComponent = (CubeAIComponent) context;
            return cubeAiComponent.CubeEntity.CurrentHp;
        }
```