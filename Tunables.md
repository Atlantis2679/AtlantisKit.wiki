# What are Tunables?
Tunables are an extension of Sendables, which essentially let you create a "tuning mode" for your robot that works with `AdvantageKit` and offers some extra features.

With AdvantageKit, any data from the dashboard must be treated as IO inputs to replay it correctly.\
For that, AdvantageKit offers multiple classes such as the `LoggedNetworkString` and `LoggedNetworkNumber` (read about them [here](https://docs.advantagekit.org/data-flow/recording-inputs/dashboard-inputs)). These classes are great for many cases, especially `LoggedDashboardChooser`, which is often used for autonomous routines choosing from the dashboard.\
However, these classes provide only partial solutions and do not cover all cases.
One major thing that you cannot achieve with this solution is putting `Sendable`s in the dashboard (read about `Sendable`s [here](https://docs.wpilib.org/he/stable/docs/software/telemetry/robot-telemetry-with-sendable.html)), leaving things that are easy to do without AdvantageKit (such as tuning a PID controller or running a command from the dashboard), very hard to implement.

**To solve this, Tunables were created!**

# Basic Usage
### Preparations
First of all, to make Tunables work, in the `Robot.java` file, you need to call `TunablesManager.update()` right after `LogFieldsTable.update()` in the `robotPeriodic()`, like this:
```java
@Override
public void robotPeriodic() {
    LogFieldsTable.updateAllTables();
    TunablesManager.update();
    // The rest of your periodic, including calling the Scheduler run().
}
```

### Adding `Sendable`s
To add `Sendable`s, simply call `TunablesManager.add()`:
```java
drivePID = new PIDController(KP, KI, KD);
TunablesManager.add("Drive PID", drivePID);
TunablesManager.add("Print Command", Commands.print("hello!"));
```
By default, the Sendables will be added to the SmartDashboard. If you would like to add them with different APIs, you can pass a third parameter with a `BiConsumer<String, Sendable>`. For example:
```java
TunablesManager.add("Wait Command", Commands.waitSeconds(5), SmartDashboard::putData); // this is the default
ShuffleboardTab commandsTab = Shuffleboard.getTab("commands");
TunablesManager.add("Wait", Commands.waitSeconds(5), commandsTab::add);
```
### Enabling Tunables
If you try to run the code now, nothing will be added to the dashboard. This is because Tunables are intended to be more of a "mode" you can enable. To enable the Tunables and actually add them to the dashboard, simply add this call:
```java
TunablesManager.enable();
```
We recommend putting it in the `testInit()` method, so it is both easy to enable and also can't be enabled on the competition field by mistake.
> Note that once enabled, you cannot disable this mode. This is since the `Sendable`s were already added to the dashboard, and cannot be removed from it.

# The `Tunable` interface
`Tunable`, just like `Sendable`, is an interface with one method - `initTunable(TunableBuilder builder)`. The `TunableBuilder` is a class implementing the `SendableBuilder`, meaning it has the same usage but with few extra methods. In fact, when adding `Sendable` to the TunablesManager, it is converted into a `Tunable`. To read about the basic methods of the `SendableBuilder`, you can read [in the WPILib docs](https://docs.wpilib.org/he/stable/docs/software/telemetry/writing-sendable-classes.html).
> Note that Tunables only support getting values from the dashboard for `Boolean`, `Double`, and `String`. If you add properties of other types, their setter will not be used. Currently, this is not considered an issue since none of the WPILib `Sendable` classes use other types of properties with setters, and the other types of values are not working very well in most dashboards. If ever there is a request to add other types, we'll happily add them with no problem.

For easy use in code, note that even though not written in the WPILib docs, both the `Tunable` and `Sendable` interfaces can be represented as a lambda expression, like this:
```java
Sendable sendable = (builder) -> {
    builder.addBooleanProperty("isTrue", this::getIsTrue, this::setIsTrue);
    builder.addDoubleProperty("num", this::getNum, this::setNum);
};
```
This is especially useful for nesting, a feature explained in the next section.
> Note that when using such lambda expression directly as a parameter to a method that can both get `Tunable` and `Sendable`, you will need to tell Java which one of the interfaces you are referring to by casting, like this: `(Tunable) (builder) -> {}`.

### Nesting
The main feature of the `Tunable` interface that is not available in the `Sendable` interface is nesting. By calling the `addChild()` method on the `TunableBuilder`, you can add another `Tunable`/`Sendable` that will be added in a sub-table of the network tables.
For example:
```java
@Override
public void initTunable(TunableBuilder builder) {
    builder.addChild("PID", pidController);
    builder.addChild("child Tunable", (Tunable) (childBuilder) -> {
        childBuilder.addChild("chooser", chooser);
        childBuilder.addStringProperty("text", this::getText, this::setText);
    });
}
```
### Setting sendable type
When defining `Sendable`, you set the sendable type using the `setSmartDashboardType()` method. When defining a `Tunable`, you can also use the `setSendableType` that takes `SendableType`, which is an enum of sendable types, so you will be less prone to spelling mistakes. In addition, this enum contains `SendableType.LIST`, which is essentially just an `"LW Subsystem"`, but most dashboards display it as a simple list. This list display is probably the best for most of the `Tunable`s you will write
> Currently, `SendableType` only contains a few types, we'll add more if requested.
 
## `TunablesTable`
The `TunablesTable` class essentially lets you build a `Tunable` by calling `add` methods to add properties or children. For example:
```java
TunablesTable tunablesTable = new TunablesTable(SendableType.LIST);
tunablesTable.addBoolean("isTrue", this::getIsTrue, this::setIsTrue);
tunablesTable.addString("Text", this::getText, this::setText);
tunablesTable.addChild("PID", pidController);
```
You can also provide a default value instead of a getter and a setter, and get a `ValueHolder` back, which will be synced with the dashboard:
```java
TunablesTable tunablesTable = new TunablesTable(SendableType.LIST);
DoubleHolder doubleHolder = tunablesTable.addNumber("num", 4.5);
ValueHolder<String> stringHolder = tunablesTable.addString("text", "Hey!");

// the same as doing this:
BooleanHolder booleanHolder = new BooleanHolder(false);
tunablesTable.addBoolean("bool", booleanHolder::get, booleanHolder::set);
```

## `TunableCommand`
As `Command` is a `Sendable`, you can add it normally to the `TunablesManager`, and it will be shown as a button in the dashboard, which can be used to run the command. This works well if you only need a button in the dashboard to run the command. However, if you want to attach additional properties (such as a PID controller, a chooser, or other tunable elements), you should use `TunableCommand`.

Defining a `TunableCommand` is the same as defining a regular `Command` and is done by extending it, only that with `TunableCommand`, you will also need to implement the `initTunable(TunableBuilder builder)` method.\
If you have an existing command that you want to turn into a `TunableCommand`, for example, one created using composition, you can use `TunableWrapperCommand`. You can create it normally using `new TunableWrapperCommand(command, tunable)`, or by using `TunableCommand.wrap(command, tunable)`. You can also create it using a lambda that gets `TunableTable` and returns the command:
```java
TunableCommand.wrap((tunablesTable) -> {
    DoubleHolder doubleHolder = tunablesTable.addNumber("number", 5.0);
    return new InstantCommand(() -> System.out.println(doubleHolder.get()));
});
```
> Notice here that the `DoubleHolder` is created outside the `InstantCommand`. That is because otherwise it won't be added until the InstantCommand runs, which can happen after the TunableCommand is already added to the dashboard, so the property will not be shown.

You now have multiple ways to add that command to the `TunableManager`:
```java
TunablesManager.add("run button", (Sendable) tunableCommand);
TunablesManager.add("tuning only", (Tunable) tunableCommand);
TunablesManager.add("both run button and tuning", tunableCommand.fullTunable());
```
> If you create your `Tunable` using a factory method, ensure the return type is `TunableCommand` and not `Command`.

## Other Tunables Implementations
As not all WPILib classes implement the `Sendable` interface, we implemented Tunable versions of the classes we thought could benefit from it, which currently include:
- `TunableTrapezoidProfile`
- `TunableSimpleMotorFeedforward`
- `TunableArmFeedforward`

Their usage is the same as with the original classes, with the only difference being they implement the `Tunable` interface, and also provide setter methods for the tunables values (eg, `setKS`, `setKV`, and `setKA` for the `TunableSimpleMotorFeedforward`)
> If you would like to see any other class implementation, feel free [to reach out](https://github.com/Atlantis2679/AtlantisKit/wiki#contact-us).