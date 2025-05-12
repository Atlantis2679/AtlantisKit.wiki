# What are Value Holders?
Value Holders are objects designed to store a value on the **heap**, instead of on the **stack**.

They serve two main purposes:

1. Overcoming Java's final/effectively-final restriction in inner scopes:
In Java, you can't modify local variables from inside a lambda or anonymous inner class unless they are final or effectively final. This code, for example, will not compile: 
   ```java
   int count = 0;
   Supplier<Integer> intSupplier = () -> {
       count++; // Error: count must be effectively final
       return count;
   };
   ```
   Using a `ValueHolder<Integer>` (or a `IntHolder`) lets you modify the value from within the lambda. For example, this will work:
   ```java
   IntHolder count = new IntHolder(0);
   Supplier<Integer> intSupplier = () -> {
       count.set(count.get() + 1);
       return count.get();
   };
   ```

2. Passing values via functional interfaces:
`ValueHolder` provides both a getter and a setter, making it useful when you need to pass a value to other functions that require a `Supplier<T>` and a `Consumer<T>`.

# Usage
You can create a `ValueHolder` as follows:
```java
ValueHolder<T> holder = new ValueHolder<T>(T initalValue);
```

For primitive types, specialized versions like IntHolder, DoubleHolder, etc., can be used:
```java
IntHolder holder = new IntHolder(0);
```

You can then access the value stored in the holder by using:
```java
holder.get(); // Getter
holder.set(0); // Setter
```

To pass these functions as a supplier and a consumer, use:
```java
holder::get;
holder::set;
```

# Usage example (From `RotationalSensorHelper`)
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
This setup allows the variable (angleToResetDegrees) to be tuned via Dashboard, and accessed elsewhere in the code, such as:
```java
resetAngle(angleToResetDegrees.get());
```