The log fields are an abstraction over AdvantageKit to provide a way to interact more easily with the log.
Currently, AdvantageKit is usually used like this:
- define abstract IO class.
- Inside it, define inputs class using `@AutoLog` or manually defining `toLog()` and `fromLog()`.
- defining implementations for the IO class by overriding the `updateInputs(inputs)` method.
- using the IO and inputs classes and call `io.updateInput(inputs)` and `Logger.processInputs(key, inputs)`.
- using the values of inputs (like `inputs.angle`) and methods of IO (like `io.setSpeed(1)`).
- record values by calling `the Logger.recordValue(key, value)`.

With log fields, this is done differently. Instead of creating an inputs object, and then updating all of its values by one `updateInputs(inputs)` method, you create a `LogFieldsTable` object and add fields to it. Each field has its own value supplier which will be used to update it each loop cycle (unless it is replay). When adding a field, another supplier will be returned - this supplier is the one you should use to get the value of the field (either the one that was logged by the given supplier or the value from a replay log). For example:
```java
LogFieldsTable fieldsTable = new LogFieldsTable("ExampleTable");
DoubleSupplier randomField = fieldsTable.addDouble("randomValue", () -> Math.random() * 10);
```
And then to get the field value just use `randomField.get()`.

For when writing a separate IO class, which is recommended for nearly all use cases, an `IOBase` class is provided for extra convenience. This is an example of IO class in the way we recommend for structure:

```java
public abstract class ExampleIO extends IOBase {
    private final BooleanSupplier isOn = fields.addDouble("isOn", this::getIsOn);
    private final Supplier<String> text = fields.addString("text", this::getText);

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
Then, to use it you would just define a fields table and the implementation of that IO you want to use:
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


A separate supplier for each field is sufficient for most cases, but in times when you have multiple fields that depend on the same thing, like in a simulation for example (multiple fields may need to use the simulation calculation of each loop cycle), you can also set a function that will run periodically before updating the fields with `setPeriodicBeforeFields(runnable)`.