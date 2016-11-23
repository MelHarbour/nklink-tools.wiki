Contains summary details of sessions rowed using the Empower Oarlock.

| Column                    | DataType    | Keys        | Comments |
|---------------------------|-------------|-------------|----------|
| PK_OarlockSessionId       | INTEGER     | PRIMARY KEY |          |
| FK_SessionId              | INTEGER     |             |          |
| BoatID                    | VARCHAR(4)  |             |          |
| SeatNumber                | INTEGER(1)  |             |          |
| PortStarboard             | INTEGER(1)  |             |          |
| OarLength                 | INTEGER(2)  |             |          |
| InboardLength             | INTEGER(2)  |             |          |
| FirmwareVersion           | VARCHAR(4)  |             |          |
| AverageCatchAngle         | INTEGER(1)  |             |          |
| AverageSlip               | INTEGER(1)  |             |          |
| AverageFinishAngle        | INTEGER(1)  |             |          |
| AverageWash               | INTEGER(1)  |             |          |
| AverageForce              | INTEGER(2)  |             |          |
| AverageMaxForce           | INTEGER(2)  |             |          |
| AveragePositionOfMaxForce | INTEGER(1)  |             |          |
| AverageWorkPerStroke      | INTEGER(2)  |             |          |
| AveragePower              | INTEGER(2)  |             |          |