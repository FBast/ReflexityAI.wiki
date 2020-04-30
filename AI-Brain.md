The AI Brain allow you to create a graph used by your AI Component.

To create your own AI Brain you have to inherit from AIBrainGraph providing your AI component class name.

```cs
    [CreateAssetMenu(fileName = "CubeGraph", menuName = "ReflexityAI/CubeGraph")]
    public class CubeGraph : AIBrainGraph<CubeAI> { }
```

Just use the Unity contextual menu to instantiate it.

![](https://user-images.githubusercontent.com/19430411/79463235-d9bed280-7ff8-11ea-8f97-326b2a760a8f.png)

![](https://user-images.githubusercontent.com/19430411/79564250-9161ec00-80ae-11ea-8329-02c4895ba334.png)

Rename the file at your convenience and select it.

![](https://user-images.githubusercontent.com/19430411/79564272-9f177180-80ae-11ea-8372-a943c00a6628.png)

The raw data display all the node currently in the graph, you don't need to change this.

Select the corresponding AI Component using the Context type dropdown, this is mainly used by Data Reader Nodes.