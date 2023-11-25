# What are the log fields?
The log fields are an abstraction over AdvantageKit to provide a way to interact more easily with the log.\
Currently, AdvantageKit is usually used like this:
- define abstract IO class.
- inside it, define inputs class using `@AutoLog` or by manually defining the `toLog` and `fromLog` methods.
- define implementations for the IO class by overriding the `updateInputs(inputs)` method.
- using the IO and inputs classes and call `io.updateInput(inputs)` and `Logger.processInputs(key, inputs)`.
- using the values of the inputs object (like `inputs.angle`) and methods of the IO object (like `io.setSpeed(1)`).
- record values by calling `the Logger.recordValue(key, value)`.
> Read more in [the AdvantageKit documentaion](https://github.com/Mechanical-Advantage/AdvantageKit/blob/main/docs/CODE-STRUCTURE.md).

With log fields, this is done differently. Instead of creating an inputs object, and then updating all of its values by one `updateInputs(inputs)` method, you create a `LogFieldsTable` object and add fields to it. Each field has its own value supplier which will be used to update it each loop cycle (unless it is replay). When adding a field, another supplier will be returned - this supplier is the one you should use to get the value of the field.
For that system to work everywhere, without relying on `periodic` methods for each place, you need to add that line to the beginning of the `robotPeriodic()`:
```java
LogFieldsTable.updateAll();
```
Then you will be able to create fields tables and add fields to them like that:
```java
LogFieldsTable fieldsTable = new LogFieldsTable("ExampleTable");
DoubleSupplier randomField = fieldsTable.addDouble("randomValue", () -> Math.random() * 10);
// to get the field value use randomField.getAsDouble()
```
### Recording outputs
You can keep recording values using `Logger.recordOutput()` as usual, but with fields table you also have the ability to record outputs with the table prefix:
```java
LogFieldsTable fieldsTable = new LogFieldsTable("ExampleTable");
fieldsTable.recordOutput("number", numberValue);
Logger.recordOutput("ExampleTable/number", numberValue); // this is the same as the previous line.
```

### Periodic before fields
While a separate supplier for each field is sufficient for most cases, in times when you have multiple fields that depend on the same thing, like in a simulation for example (multiple fields may need to use the simulation calculation of each loop cycle), you can also set a function that will run periodically before updating the fields:
```java
fieldsTable.setPeriodicBeforeFields(() -> {
    // Do something periodically before the fields.
});
```
Note that you should set it before adding the fields, so it will run before them in the initialization cycle too.

### initialization loop cycle
To make the fields updated for the initialization loop cycle, you need to call `update()` on the log fields table. Make sure you call it after any initialization that is used for the fields suppliers (eg. initializing a sensor object that is used in a field supplier), but before you use the fields values.
> You can read more about why it is needed in [the AdvantageKit documentaion](https://github.com/Mechanical-Advantage/AdvantageKit/blob/main/docs/COMMON-ISSUES.md#uninitialized-inputs). 

# Separate IO class

When writing a separate IO class, which is recommended for nearly all use cases, an `IOBase` class is provided for extra convenience. This is an example of an IO class in the recommended structure:

```java
public abstract class ExampleIO extends IOBase {
    public final BooleanSupplier isOn = fields.addDouble("isOn", this::getIsOn);
    public final Supplier<String> text = fields.addString("text", this::getText);

    public ExampleIO(LogFieldsTable fieldsTable) {
        super(fieldsTable);
    }

    // inputs
    protected abstract boolean getIsOn();

    protected abstract String getText();

    // outputs
    public abstract void turnOn();
}
```
> Notice that the inputs getter methods are set to `protected`. This is to avoid accidentally using them directly to get the value instead of using the value from the field. The only problem is that `protected` also allows access to classes in the same package. For that reason, it's recommended to create an `io` folder and put all the IO classes inside of it.

Now, to create implementations of that IO, you just need to implement those methods.
> To define a periodic function to run before updating the fields, just override the `periodicBeforeFields` method of `IOBase`. `IOBase` sets it to the fields table automatically on creation.

Then, to use it you only need to define a fields table and the implementation of that IO you want to use:
```java
LogFieldsTable fieldsTable = new LogFieldsTable("Example");
ExampleIO io = new ExampleIOImpl(fieldsTable);
```
And use the io like this:
```java
io.isOn.getAsBoolean();
io.text.get();
io.turnOn();
```
> Don't forget to add `fieldsTable.update()` call at the beginning of the constructor if you want to use fields value in the initialization loop cycle.

# Advantages of log fields
Using log fields has multiple advantages over using AdvantageKit in the traditional way outlined above.
- no need to rely on having `periodic` methods in every place you use it.
- it is easier to create IO class implementations and you can't accidentally forget to update some input like in the `updateInputs` method.
- no separation for two objects `io` and `inputs` for the getters and setters of the IO, everything is inside the `io` object with a clear distinction of fields and output methods.
- you don't have to create a "dummy" implementation for a replay that will have a blank `updateInputs` method, as fields will only be updated by their given supplier if not in a replay.
- easy way to organize the outputs with the same structure as the inputs.
- overall less boilerplate code and subjectively cleaner, more readable, maintainable code, with fewer potential errors.