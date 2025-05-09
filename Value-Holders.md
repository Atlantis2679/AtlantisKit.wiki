# What are Value Holders?
Value Holders are objects design to store a value on the Heap, instead of the Stack. They provide a getter and a setter to access the stored value. They are useful when you need access to a variable in a inner scope then the one where it was defined, or when you want to pass a getter and setter to a function.

## Usage
You can create a `ValueHolder` as following:
```java
ValueHolder holder = new ValueHolder<T>(T initalValue);
```

You can also create a premitive type `ValueHolder`, for example `IntHolder`:
```java
IntHolder holder = new IntHolder(0);
```

You can then access the value stored in the holder by using:
```java
holder.get();
```

You can set the holder value using:
```java
holder.set();
```

## Usage example (From `RotationalSensorHelper`)
A `TunableBuilder` requires getters and setters to a variable when adding a tunable property, so we create a `ValueHolder`, and pass it's getters and setters
to the builder:
```java
@Override
public void initTunable(TunableBuilder builder) {
    DoubleHolder angleToResetDegrees = new DoubleHolder(0);
    builder.addDoubleProperty("raw angle measurment",
            this::getMeasuredAngle, null);

    builder.addDoubleProperty("calculated angle", this::getAngle, null);

    builder.addDoubleProperty("offset", this::getOffset,
                this::setOffset);

    builder.addDoubleProperty("angle to reset", angleToResetDegrees::get,
            angleToResetDegrees::set);

    builder.addChild("reset!", new InstantCommand(() -> {
        resetAngle(angleToResetDegrees.get());
    }).ignoringDisable(true));
}
```