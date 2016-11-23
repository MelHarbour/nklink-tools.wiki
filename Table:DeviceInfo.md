Contains details about devices.

| Column                    | DataType    | Keys        | Comments |
|---------------------------|-------------|-------------|----------|
| PK_DeviceInfoId           | INTEGER     | PRIMARY KEY |          |
| FK_SpeedCoachId           | INTEGER     |             |          |
| ModelString               | VARCHAR(32) |             |          |
| NameString                | VARCHAR(32) |             |          |
| FwVersion                 | VARCHAR(16) |             |          |
| BleFwVersion              | VARCHAR(16) |             |          |