# What are Tuneables?
Tuneables are an extension over Sendables which essentially lets you create a "tuning mode" for your robot, that works with `AdvantageKit` and also offers some extra features.

With AdvantageKit, getting data from the dashboard must be treated as IO inputs, in order to be able to replay it correctly.\
As of now, AdvantageKit offers a couple of classes that make it easy to do (read about them [here](https://github.com/Mechanical-Advantage/AdvantageKit/blob/main/docs/RECORDING-INPUTS.md#dashboard-options--networktables-inputs)). These classes are great for a lot of cases, especially `LoggedDashboardChooser` which is used a lot for choosing autonomous routines from the dashboard.\
With that said, they only give partial solutions and do not cover all cases.
One major thing that you cannot achieve with this solution, is putting `Sendable`s in the dashboard (read about `Sendable`s [here](https://docs.wpilib.org/he/stable/docs/software/telemetry/robot-telemetry-with-sendable.html)), leaving things that are easy to do without AdvantageKit (such as tuning PID controller or running command from the dashboard), very hard to implement.

**To solve this - Tuneables were created!**

# Basic Usage
### Preparations
First of all, to make Tuneables work, you need to add `TuneablesManager.update()` right after the `LogFieldsTable.update()` in the `robotPeriodic()` in the `Robot.java` file, like this:
```java
@Override
public void robotPeriodic() {
    LogFieldsTable.updateAllTables();
    TuneablesManager.update();
    // The rest of your periodic, including calling the Scheduler run().
}
```
> If you use the RobotBase `Robot.java` file, this line should already be there.

### Adding `Sendable`s
To add `Sendable`s, simply call the `add()` method on `TuneablesManager`:
```java
drivePID = new PIDController(KP, KI, KD);
TuneablesManager.add("Drive PID", drivePID);
TuneablesManager.add("Print Command", Commands.print("hello!"));
```
By default, the Sendables will be added to the SmartDashboard. If you would like to add them with different APIs, you can pass a third parameter with a `BiConsumer<String, Sendable>`. For example:
```java
TuneablesManager.add("Wait Command", Commands.waitSeconds(5), SmartDashboard::putData); // this is the default
ShuffleboardTab commandsTab = Shuffleboard.getTab("commands");
TuneablesManager.add("Wait", Commands.waitSeconds(5), commandsTab::add);
```
### Enabling Tuneables
If you will try to run the code now, nothing will be added to the dashboard. this is because Tuneables are intended to be more of a "mode" you can enable. To enable the Tuneables and actually add them to the dashboard, simply call `TuneablesManager.enable()`. If you use the RobotBase `Robot.java`, this call should already be in the `testInit()` method.
> Note that once enabled, you cannot disable this mode, since the Sendables were already added to the dashboard.

# The `Tuneable` interface
`Tuneable`, just like `Sendable`, is an interface with one method - `initTuneable(TuneableBuilder builder)`. The `TuneableBuilder` is a class implementing the `SendableBuilder`, meaning it has the same usage but with few extra methods. In fact, when adding `Sendable` to the TuneablesManager, it is converted into a `Tuneable`. To read about the basic methods of the `SendableBuilder`, you can read [in the WPILib docs](https://docs.wpilib.org/he/stable/docs/software/telemetry/writing-sendable-classes.html).\
Also, even though not written in the WPILib docs, both the `Tuneable` and `Sendable` interface can be represented as a lambda expression, like this:
```java
Sendable sendable = (builder) -> {
    builder.addBooleanProperty("isTrue", this::getIsTrue, this::setIsTrue);
    builder.addDoubleProperty("num", this::getNum, this::setNum);
}
```
This is especially useful for nesting, which is explained in the next section.
> Note that when using such lambda expression directly as a parameter to a method that can both get `Tuneable` and `Sendable`, you will need to tell java which one you are referring to by casting, like this: `(Tuneable) (builder) -> {}`.

### Nesting
The main feature of the `Tuneable` interface that is not available in the `Sendable` interface, is nesting. By calling the `addChild()` method on the `TuneableBuilder`, you can add another `Tuneable`/`Sendable` that will be added in a sub-table of the network tables.
For example:
```java
@Override
public void initTuneable(TuneableBuilder builder) {
    builder.addChild("PID", pidController);
    builder.addChild("child Tuneable", (Tuneable) (childBuilder) -> {
        builder.addChild("chooser", chooser);
        builder.addStringProperty("text", this::getText, this::setText);
    });
}
```
### Setting sendable type
When defining `Sendable`, you set the sendable type using the `setSmartDashboardType()` method. When defining `Tuneable`, you can use the `setSendableType` that gets a parameter of type `SendableType`, which is an enum of sendable types, so you will be less prone to spelling mistakes. In addition, this enum contains `SendableType.LIST`, which is essentially just an `"LW Subsystem"`, but most dashboards display it as a simple list. This list display is probably the best for most of the `Tuneable`s you will write.