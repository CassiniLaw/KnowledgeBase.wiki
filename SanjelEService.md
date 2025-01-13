# UseCase
![Usecase](https://github.com/Sanjel-Energy-Services/SanjelEService/assets/37645176/ca78a4c0-6d7f-441d-b30e-43402a6abec9)


# Buiness Process

```mermaid
stateDiagram
state choose<<choice>>
[*]--> ReceiveJobOppotunitity
ReceiveJobOppotunitity --> JobDesign(CreateProgram)
JobDesign(CreateProgram) --> JobBiding
JobBiding-->choose
choose-->DropJob:LoseJob
choose-->JobPlanning(CreateCallSheet):WinJob
DropJob-->[*]
JobPlanning(CreateCallSheet)-->ResourceDispatching(SendNotification)
ResourceDispatching(SendNotification)-->JobOperation(LocalJob)
note left of JobOperation(LocalJob)
Job Progress Tracking
end note
JobOperation(LocalJob)-->PostJobVerification
PostJobVerification-->Invoicing
Invoicing-->[*]