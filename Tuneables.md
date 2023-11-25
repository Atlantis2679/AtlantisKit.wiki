# What are Tuneables?
Tuneables are an extension over Sendables which essentially lets you create a "tuning mode" for your robot, that works with `AdvantageKit` and also offers some extra features.

## Why is it needed?
With AdvantageKit, getting data from the dashboard must be treated as IO inputs, in order to be able to replay it correctly.\
As of now, AdvantageKit offers a couple of classes that make it easy to do (read about them [here](https://github.com/Mechanical-Advantage/AdvantageKit/blob/main/docs/RECORDING-INPUTS.md#dashboard-options--networktables-inputs)). These classes are great for a lot of cases, especially `LoggedDashboardChooser` which is used a lot for choosing autonomous routines from the dashboard.\
With that said, they only give partial solutions and do not cover all cases.
One major thing that you cannot achieve with this solution, is putting `Sendable`s in the dashboard (read about `Sendable`s [here](https://docs.wpilib.org/he/stable/docs/software/telemetry/robot-telemetry-with-sendable.html)), leaving things that are easy to do without AdvantageKit (such as tuning PID controller or running command from the dashboard), very hard to implement.

**To solve this - Tuneables were created!**

## How to use it?
First of all, to make Tuneables work, you need to add `TuneablesManager.update()` right after the `LogFieldsTable.update()` in the `robotPeriodic()`, like this:
```java
@Override
public void robotPeriodic() {
    LogFieldsTable.updateAllTables();
    TuneablesManager.update();
    // The rest of your periodic, including calling the Scheduler run().
}
```
