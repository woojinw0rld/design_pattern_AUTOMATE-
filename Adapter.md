```mermaid
classDiagram
    direction TB

    class IAutomatable {
        <<interface>>
        +GameLocation Location
        +Rectangle TileArea
    }

    class IMachine {
        <<interface>>
        +GetState() MachineState
        +GetOutput() ITrackedStack
        +SetInput(IStorage input) bool
    }

    class FishPondMachine {
        +GetState() MachineState
        +GetOutput() ITrackedStack
        +SetInput(IStorage input) bool
    }
    class JunimoHutMachine  {
        +GetState() MachineState
        +GetOutput() ITrackedStack
        +SetInput(IStorage input) bool
    }
    class ShippingBinMachine  {
        +GetState() MachineState
        +GetOutput() ITrackedStack
        +SetInput(IStorage input) bool
    }

    class FishPond {
        <<game class>>
    }
    class JunimoHut{
        <<gameclass>>
    }
    class ShippingBin{
        <<gameclass>>
    }
    class BaseMachine {
        <<abstract>>
        +GetState() MachineState
        +GetOutput() ITrackedStack
        +SetInput(IStorage input) bool
    }

    class MachineGroup{
        Machine IMachine
    }

    IAutomatable <|-- IMachine
    IMachine <|.. BaseMachine
    BaseMachine <|-- FishPondMachine
    BaseMachine <|-- JunimoHutMachine
    BaseMachine <|-- ShippingBinMachine
    FishPondMachine --> FishPond : Machine
    JunimoHutMachine --> JunimoHut : Machine
    ShippingBinMachine --> ShippingBin : Bin
    MachineGroup "1" o-- "*" IMachine : Machines

    note for IMachine "Target"
    note for FishPondMachine "Adapter"
    note for FishPond "Adaptee(게임 클래스)"
    note for MachineGroup "Client"
    note for ShippingBinMachine "Adpter"
    note for JunimoHutMachine "Adpter"
    note for JunimoHut "Adaptee(게임 클래스)"
    note for ShippingBin "Adaptee(게임 클래스)"

```

```C#
//MachineGroup
foreach (IMachine machine in this.Machines) // Client는 Target만 사용 
{
    if (this.MachinePauseExpiries.ContainsKey(machine))
        continue;

    switch (machine.GetState()) // Target 인터페이스만 호출
    {
        case MachineState.Done:
            outputReady.Add(machine);
            break;

        case MachineState.Empty:
            inputReady.Add(machine);
            break;
    }
}

//FishpondMachine
public override MachineState GetState()
{
    if (this.Machine.isUnderConstruction())       // FishPond의 API
        return MachineState.Disabled;              // FishPond 필드 → MachineState로 변환 
    return this.Machine.output.Value != null       
        ? MachineState.Done
        : MachineState.Processing;
}


```