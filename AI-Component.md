The AI Component allow you to transfer contextual information to brain graph Nodes.
Moreover it allow you to parameter your AI using the inspector.

To create your own AIComponent you have to inherit from AbstractAIComponent

```cs
    public class CubeAIComponent : AbstractAIComponent {
        
        // External References
        [HideInInspector] public CubeEntity CubeEntity;
        public List<CubeEntity> OthersCubeEntities => GameManager.CubeEntities
            .Where(entity => entity != CubeEntity).ToList();
        
        private void Awake() {
            CubeEntity = GetComponent<CubeEntity>();
        }

    }
```

Add the component to any GameObject (prefab or in scene) associated to this AI (an enemy for exemple).

![Screenshot_317](https://user-images.githubusercontent.com/19430411/79565981-0c78d180-80b2-11ea-8d64-8505b744bfb6.png)

* Utility AI Brain : Here you can add one or more ai brain graph which will be used by the component.
* Time Between Refresh : You can customize the time in second between refresh of the AI brain, the shorter is the most resource intensive.
* Options Resolution : This dropdown allow you to choose between robotic (predictive resolution with always best option picked) or human (randomized pick from best options).