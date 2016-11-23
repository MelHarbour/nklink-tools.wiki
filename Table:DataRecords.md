Contains individual data points recorded during a session.

| Column                    | DataType    | Keys        | Comments |
|---------------------------|-------------|-------------|----------|
| PK_DataRecordId           | INTEGER     | PRIMARY KEY |          |
| FK_IntervalId             | INTEGER     |             |          |
| Type                      | INTEGER(1)  |             |          |
| ElapsedTime               | INTEGER(4)  |             |          |
| Latitude                  | REAL        |             |          |
| Longitude                 | REAL        |             |          |
| SpeedGps                  | INTEGER(2)  |             |          |
| SpeedImpeller             | INTEGER(2)  |             |          |
| DistanceGps               | INTEGER(4)  |             |          |
| DistanceImpeller          | INTEGER(4)  |             |          |
| StrokeRate                | INTEGER(1)  |             |          |
| StrokeCount               | INTEGER(4)  |             |          |
| HeartRate                 | INTEGER(1)  |             |          |
| BaseElapsedTime           | INTEGER(4)  |             |          |
| Calories                  | INTEGER(4)  |             |          |