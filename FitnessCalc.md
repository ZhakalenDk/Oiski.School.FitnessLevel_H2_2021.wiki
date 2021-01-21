```cs
namespace Oiski.School.FitnessLevel_H2_2021.Application
```
```cs
public class FitnessCalc
```

### Properties
Access | Type | Name | Description
---|---|---|---|
public | `decimal` | Weight | The persons weight in kilograms
public | `int` | RestingHeartRate | The persons heart rate, while resting, in Beats Pr. Minute (BPM)
public | `int` | MaxHeartRate | The maximum heart rate, while exercising, in Beats Pr. Minute (BPM)

### Methods
Access | Return Type | Definition | Description |
---|---|---|---|
public | `int` | GetFitnessLevel() | Calculates the **Fitness Level** of a person based on his/her `MaxHeartRate` and `RestingHeartRate`. This Returns an `int` value rounded to the nearest integer that represents a persons **Fitness Level**
public | `decimal` | GetVO2Max() | Calculates a person **VO2 Max Score** based on `GetFitnessLevel` and the persons `Weight`. This will return a `decimal` value truncated to 1 `decimal` point that represents a persons `VO2 Max Score`