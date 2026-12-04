```mermaid
classDiagram
    direction TB

    class MachineGroupFactory {
        +GetMachineGroups()
        -FloodFillGroup()
    }
    class LocationFloodFillIndex {
        +GetEntities(tile)
    }
    class MachineGroupBuilder {
        +Add(machine)
        +Add(container)
        +Add(tileArea)
        +Build()
    }
    class MachineGroup

    MachineGroupFactory ..> LocationFloodFillIndex : 타일별 객체 조회
    MachineGroupFactory ..> MachineGroupBuilder : 발견한 대상 추가 후 Build
    MachineGroupBuilder ..> MachineGroup : 수집 결과로 생성
```