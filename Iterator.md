```mermaid
classDiagram
    direction LR

    class StorageManager {
        +GetItems()
    }
    class IContainer {
        <<interface>>
    }
    class ChestContainer {
        +GetEnumerator()
    }
    class IEnumerable~ITrackedStack~ {
        <<interface>>
        +GetEnumerator()
    }
    class IEnumerator~ITrackedStack~ {
        <<interface>>
    }

    StorageManager ..> IContainer : foreach로 순회
    ChestContainer ..|> IContainer
    IContainer --|> IEnumerable
    ChestContainer ..> IEnumerator : yield return 기반 반복자
```