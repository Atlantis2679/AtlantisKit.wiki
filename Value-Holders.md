# What are Value Holders?
Value Holders are objects designed to store a value on the Heap, instead of on the Stack.

They serve two different purposes, 

provide a getter and a setter to access the stored value. They are useful when you need access to a variable in an inner scope than the one where it was defined, or when you want to pass a getter and setter to a function.

## Usage
You can create a `ValueHolder` as follows:
```java
ValueHolder<T> holder = new ValueHolder<T>(T initalValue);
```

You can also create a primitive type `ValueHolder`, for example `IntHolder`:
```java
IntHolder holder = new IntHolder(0);
```

You can then access the value stored in the holder by using:
```java
holder.get();
```

You can set the holder value using:
```java
holder.set(0);
```

## Usage example (From `RotationalSensorHelper`)
A `TunableBuilder` requires getters and setters for a variable when adding a tunable property, so we create a `ValueHolder`, and pass its getters and setters to the builder:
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