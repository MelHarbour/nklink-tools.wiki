Contains summary details of intervals rowed.

| Column                    | DataType    | Keys        | Comments          |
|---------------------------|-------------|-------------|-------------------|
| PK_IntervalId             | INTEGER     | PRIMARY KEY |                   |
| FK_SessionId              | INTEGER     |             |                   |
| IntervalNumber            | INTEGER(1)  |             |                   |
| StartTime                 | INTEGER(8)  |             |                   |
| TotalElapsedTime          | INTEGER(4)  |             | Measured in ms    |
| TotalDistance             | INTEGER(4)  |             |                   |
| AverageStrokeRate         | INTEGER(1)  |             |                   |
| AverageHeartRate          | INTEGER(1)  |             |                   |
| AverageSpeed              | INTEGER(2)  |             | Double real value |
| TotalStrokeCount          | INTEGER(4)  |             |                   |
| IntervalType              | INTEGER(1)  |             |                   |
| TotalCalories             | INTEGER(4)  |             |                   |