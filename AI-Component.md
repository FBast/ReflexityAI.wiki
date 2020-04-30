The AI Component allow you to transfer contextual information to brain graph Nodes.
Moreover it allow you to parameter your AI using the inspector.

To create your own AI component you have to inherit from ReflexityAI

```cs
    public class CubeAI : ReflexityAI {
        
        // External References
        [HideInInspector] public CubeEntity CubeEntity;
        public List<CubeEntity> OthersCubeEntities => GameManager.CubeEntities;
        
        private void Awake() {
            CubeEntity = GetComponent<CubeEntity>();
        }

    }
```

Add the component to any GameObject (prefab or in scene) associated to this AI (an enemy for exemple).

![](https://user-images.githubusercontent.com/19430411/80706580-d2172780-8ae8-11ea-9aab-f386b2c7bdff.png)

* Utility AI Brain : Here you can add one or more ai brain graph which will be used by the component.
* Time Between Refresh : You can customize the time in second between refresh of the AI brain, the shorter is the most resource intensive.
* Options Resolution : This dropdown allow you to choose between robotic (predictive resolution with always best option picked) or human (randomized pick from best options).