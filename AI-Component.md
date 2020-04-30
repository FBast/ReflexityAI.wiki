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

* AI Brain : Here you can add one or more ai brain graph which will be used by the component.
* On Enable Queuing : If you check this the AI will be processed OnEnable.
* Queuing Loop : If you check this the AI will be automatically processed in a loop.
* Option Resolution : This dropdown allow you to select between robotic and human.
* * Robotic : The AI will always take the best option or the first one (if all equals).
* * Human : The AI will randomize between the best options.
* Multi Brain Interaction : This dropdown allow you to select which option will be choose between brains.
* * Cooperative : Each best option per brain are executed.
* * Competitive : The best option for all brain is executed.
* Local AI Brains : All AI Brains are copied inside this list, you can access the local copy in runtime to display the ports values but all copy are destroyed when the application quit.