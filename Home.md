# How to start using xNodeUtilityAI

- Firstly, download the last release and import it into your Unity Project

- Create a MyAIBrain inheriting from AbstractAIBrain

`[Serializable, CreateAssetMenu(fileName = "MyAIBrain ", menuName = "AI/MyAIBrain ")]
    public class MyAIBrain : AbstractAIBrain {}`

- Create a MyAIComponent inheriting from AbstractAIComponent and add it to your GameObject

`public class MyAIComponent : AbstractAIComponent {
       
        // External References Here

        private void Start() {
            InvokeRepeating("ThinkAndAct", 0, 0.1f);
        }

        private void ThinkAndAct() {
            AIOption option = ChooseOption();
            if (option == null) return;
            option.ExecuteActions(this);
        }
        
    }`

