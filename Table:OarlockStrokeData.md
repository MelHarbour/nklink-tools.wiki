Contains details of individual strokes rowed using the Empower Oarlock.

| Column                   | DataType    | Keys        | Comments |
|--------------------------|-------------|-------------|----------|
| PK_OarlockStrokeRecordId | INTEGER     | PRIMARY KEY |          |
| FK_OarlockSessionId      | INTEGER     |             |          |
| FK_DataRecordId          | INTEGER     |             |          |
| CycleTime                | INTEGER     |             |          |
| AverageHandleForce       | INTEGER(2)  |             |          |
| RealWorkPerStroke        | INTEGER(2)  |             |          |
| DriveTime                | INTEGER(2)  |             |          |
| CatchAngle               | INTEGER(2)  |             |          |
| FinishAngle              | INTEGER(1)  |             |          |
| MaxHandleForce           | INTEGER(1)  |             |          |
| PositionOfMaxForce       | INTEGER(2)  |             |          |
| Slip                     | INTEGER(1)  |             |          |
| Wash                     | INTEGER(1)  |             |          |
| Power                    | INTEGER(1)  |             |          |
| EffectiveLength          | INTEGER(2)  |             |          |
