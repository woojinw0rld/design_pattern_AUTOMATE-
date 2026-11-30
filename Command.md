```mermaid
classDiagram
    direction LR

    class CommandHandler {
        -BuildCommands()
    }
    class GenericCommandHandler {
        +Handle(args)
    }
    class ICommand {
        <<interface>>
        +Handle(args)
    }
    class BaseCommand {
        <<abstract>>
    }
    class ResetCommand
    class SummaryCommand
    class MachineManager {
        +Reset()
        +GetActiveMachineGroups()
    }

    GenericCommandHandler <|-- CommandHandler
    GenericCommandHandler --> ICommand : 이름으로 찾아 Handle 호출
    BaseCommand ..|> ICommand
    BaseCommand <|-- ResetCommand
    BaseCommand <|-- SummaryCommand
    ResetCommand --> MachineManager : Reset
    SummaryCommand --> MachineManager : 활성 그룹 조회
```