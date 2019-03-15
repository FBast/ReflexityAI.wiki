# How to start using xNodeUtilityAI

- Firstly, download the last release and import it into your Unity Project.
- Create a script MyAIBrain inheriting from AbstractAIBrain.
- Create a script MyAIComponent inheriting from AbstractAIComponent and add it to your GameObject.
- Create scripts inheriting from SimpleActionNode, SimpleEntryNode or CollectionEntryNode.
- Create a MyAIBrain using Unity ScriptableObject contextual menu.
- Add your custom nodes on the Node graph with UtilityNode and OptionNode.
- ...
- Make profit !

## AI Brain
The AI Brain allow you to create a graph to link into your AI Component.

## AI Component
The AI Component allow you to transfer contextual information to your Entry and Action nodes.
Moreover it allow you to retrieve the best choosen option using the ChooseOption() method and to execute the linked action with the ExecuteActions(this) method.

