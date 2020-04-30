The AI Brain allow you to create a graph used by your AI Component.

To create your own AI Brain you have to inherit from AIBrainGraph providing your AI component class name.

```cs
    [CreateAssetMenu(fileName = "CubeGraph", menuName = "ReflexityAI/CubeGraph")]
    public class CubeGraph : AIBrainGraph<CubeAI> { }
```

Just use the Unity contextual menu to instantiate it.

![](https://user-images.githubusercontent.com/19430411/80706244-443b3c80-8ae8-11ea-96a8-eff0bf9d8502.png)

![](https://user-images.githubusercontent.com/19430411/80706278-57e6a300-8ae8-11ea-9419-eab8bb4e62e0.png)

Now double click on your file and start creating your brain graph using the right click xNode contextual menu.

![](https://user-images.githubusercontent.com/19430411/80706342-73ea4480-8ae8-11ea-8eec-25a52264edab.png)

