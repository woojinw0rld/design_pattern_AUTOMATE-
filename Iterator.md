```mermaid
classDiagram
    direction TB

    class StorageManager {
        +GetItems() IEnumerable~ITrackedStack~
    }
    class IEnumerable~T~ {
        <<interface>>
        +GetEnumerator() IEnumerator~T~
    }
    class IEnumerator~T~ {
        <<interface>>
        +Current : T
        +MoveNext() bool 
        +Reset() 
    }
    class IContainer {
        <<interface>>
        Inventory IInventory
    }
    class ChestContainer {
        +GetEnumerator() IEnumerator~ITrackedStack~
    }
    class ChestContainerEnumerator {
        <<compiler-generated>>
        +Current : ITrackedStack
        +MoveNext() bool
        +Reset()
    }
   
   
    IEnumerable~T~ <|-- IContainer
    IContainer <|.. ChestContainer
    IEnumerator~T~ <|.. ChestContainerEnumerator
    ChestContainer  "1" o-- "*"  ChestContainerEnumerator : creates (yield return)
    StorageManager --> IContainer : iterates
    note for IEnumerable "Agreegate"
    note for IEnumerator "Iterator"
    note for ChestContainer "ConcreateAgreegate"
    note for StorageManager "Client"
    note for ChestContainerEnumerator "ConcreateIterator"
    note for ChestContainerEnumerator "컴파일러가 자동으로 생성해줌."
```

MoveNext == hasNext() Next() 
Reset() 은 처음부터.

```C#

// ChestContainer.cs:146 
public IEnumerator<ITrackedStack> GetEnumerator()
{
    foreach (Item? item in this.GetInventory().ToArray())
    {
        ITrackedStack? stack = this.GetTrackedItem(item);
        if (stack != null)
            yield return stack;
    }
}

// StorageManager.cs:94
foreach (IContainer container in this.OutputContainers)
    foreach (ITrackedStack stack in container)   // 내부적으로 GetEnumerator() → MoveNext()/Current 호출
        if (stack.Count > 0)
            yield return stack;
```