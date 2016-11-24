Contains individual data points recorded during a session.

| Column                    | DataType    | Keys        | Comments          |
|---------------------------|-------------|-------------|-------------------|
| PK_DataRecordId           | INTEGER     | PRIMARY KEY |                   |
| FK_IntervalId             | INTEGER     |             |                   |
| Type                      | INTEGER(1)  |             | 0 = Stroke; 7 = Start Position |
| ElapsedTime               | INTEGER(4)  |             |                   |
| Latitude                  | REAL        |             | Degrees           |
| Longitude                 | REAL        |             | Degrees           |
| SpeedGps                  | INTEGER(2)  |             | Measured in cm/s  |
| SpeedImpeller             | INTEGER(2)  |             | Measured in cm/s  |
| DistanceGps               | INTEGER(4)  |             |                   |
| DistanceImpeller          | INTEGER(4)  |             |                   |
| StrokeRate                | INTEGER(1)  |             | Double real value |
| StrokeCount               | INTEGER(4)  |             |                   |
| HeartRate                 | INTEGER(1)  |             |                   |
| BaseElapsedTime           | INTEGER(4)  |             |                   |
| Calories                  | INTEGER(4)  |             |                   |