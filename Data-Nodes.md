# Data Reader

The Data Reader use reflection to fetch all fields and properties from your AI Component.

![](https://user-images.githubusercontent.com/19430411/79568230-c58cdb00-80b5-11ea-9a46-5f4b5ec8ae9b.png)

```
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

# Data Selector

The Data Selector can be used to select sub data into fields or properties selected from a data reader or from another data selector.

![](https://user-images.githubusercontent.com/19430411/79568344-f5d47980-80b5-11ea-8123-86b858fdfb67.png)

# Data Iterator

The Data Iterator can be used to iterate other data list. It must be connected to an option node using the Linked Option port. Each element thus creates a new option and the corresponding data can be used like a selector output.

![](https://user-images.githubusercontent.com/19430411/79568188-b0b04780-80b5-11ea-9098-bd1b145ce753.png)