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

2. Access the value by pointer and not by value. This allows primitive types to be updated from other functions (or scopes). For non-primitive objects, it also allows to replace and update the current instance stored with a new instance, if needed. 

# Usage
You can create a `ValueHolder<T>` as follows:
```java
ValueHolder<T> holder = new ValueHolder<T>(T initialValue);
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

> Tip: You can use `holder::get` and `holder::set` when passing a `Supplier` or a `Consumer` to the value.

# Usage examples

### Usage Inside a command:
Consider the following example of a command that is using `TrapezoidProfile` object 
```java
ValueHolder<TrapezoidProfile.State> referenceState = new ValueHolder<TrapezoidProfile.State>(null);
Command command = pivot.run(() -> {
    referenceState.set(pivot.calculateTrapezoidProfile(
        0.02,
        referenceState.get(),
        new TrapezoidProfile.State(desiredAngleDeg.getAsDouble(), 0)
    ));

    double voltage = pivot.calculateVoltage(
        referenceState.get().position,
        referenceState.get().velocity);
    
    pivot.setVoltage(voltage);
});
```

### With a `TunableBuilder`:
A `TunableBuilder` requires getters and setters for a variable when adding a tunable property, so we create a `ValueHolder`, and pass its getters and setters to the builder:
```java
@Override
public void initTunable(TunableBuilder builder) {
    DoubleHolder angleToResetDegrees = new DoubleHolder(0);

    builder.addDoubleProperty("angle to reset", angleToResetDegrees::get,
            angleToResetDegrees::set);

    builder.addChild("reset!", new InstantCommand(() -> {
        resetAngle(angleToResetDegrees.get());
    }).ignoringDisable(true));
}
```
This setup allows the variable (`angleToResetDegrees`) to be tuned via Dashboard, and then hit the "reset!" button, which will call:
`resetAngle(angleToResetDegrees.get())`, and reset the angle to the tuned value.