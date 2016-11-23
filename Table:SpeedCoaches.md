Contains details of any SpeedCoaches registered with the database.

| Column            | DataType    | Keys        | Comments |
|-------------------|-------------|-------------|----------|
| PK_SessionId      | INTEGER     | PRIMARY KEY |          |
| FK_DeviceinfoId   | INTEGER     |             |          |
| Name              | VARCHAR(32) |             |          |
| SessionType       | INTEGER(1)  |             |          |
| SystemOfUnits     | INTEGER(1)  |             |          |
| SpeedInput        | INTEGER(1)  |             |          |
| StartTime         | INTEGER(8)  |             |          |
| TotalElapsedTime  | INTEGER(4)  |             |          |
| TotalDistance     | INTEGER(4)  |             |          |
| AverageStrokeRate | INTEGER(1)  |             |          |
| AverageHeartRate  | INTEGER(1)  |             |          |
| AverageSpeed      | REAL        |             |          |
| StoreCompleted    | INTEGER(1)  |             |          |
| ProfileAge        | INTEGER(1)  |             |          |
| ProfileHeight     | INTEGER(1)  |             |          |
| ProfileWeight     | INTEGER(2)  |             |          |
| TotalCalories     | INTEGER(4)  |             |          |