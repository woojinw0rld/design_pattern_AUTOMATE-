```mermaid
classDiagram
    direction TB

    class ModEntry {
        +Entry()
        -OnUpdateTicked()
    }
    class ModGameLoopEvents {
        +UpdateTicked
    }
    class ManagedEvent~UpdateTickedEventArgs~ {
        +Add()
        +Remove()
        +Raise()
    }
    class EventHandler~UpdateTickedEventArgs~ {
        <<delegate>>
    }

    ModEntry ..> ModGameLoopEvents : UpdateTicked 구독
    ModGameLoopEvents ..> ManagedEvent : 등록과 해제 전달
    ManagedEvent --> EventHandler : 등록된 콜백 보관과 호출
    ModEntry ..> EventHandler : OnUpdateTicked 등록
```