# What is the perpose of the helpers?
The helpers are a set of generic are a set of generic helper classes design to preform a specific task, such as managing a rotation sensor.
The mostly do not relate to each other in any way, and currently there is only one such helper class included in the library, although we consider adding more in the future.

## Rotational Sensor Helper
### What it is
`RotaionalSensorHelper` is design to help you manage your rotational sensors in a simplified way, and it provides 
more functionality such as velocity calculation, angle wrapping, offsets, and more

### Creating a `RotationalSensorHelper`
You can create a `RotationalSensorHelper`, as following:
```java
RotationalSensorHelper rotationalSensor = new RotationalSensorHelper(double initialMeasuredAngle, double initialOffset)
```
> Providing an initial offset is optional, and the offset will default to 0

You then need to update the `RotaionalSensorHelper` periodicly with the newest value form the sensor, for example:
```java
gyroAngleDegreesCW.update(gyroIO.angle.getAsDouble());
```

> Tip: When using a `RotaionalSensorHelper`, save the measurement unit in the variable's name, so you won't forget the units you are measuring in, as `RotaionalSensorHelper` doesn't provide a unit's support

### Getting the angle and the velocity
You can get the angle by using:
```java
rotationalSensor.getAngle()
```
> You can also use `getMeasuredAngle()` in order to get the "raw" angle

In order to get calculated velocity, use:
```java
rotationalSensor.getVelocity();
```

### Setting an angle wrapping
Angle warpping is a way to warp each possible angle to a specific range, (for example [-180, 180)).
This is useful since the values from the sensor are not guaranteed to be within a range (for example, a sensor output can be something with little to none meaning (for example, 562 degrees).

In order to use angle wrapping, you need to enable continous warp:
```java
rotationalSensor.enableContinousWrap(double upperBound, double lowerBound);
```

For example:
```java
gyroAngleDegreesCW.enableContinousWrap(0, 360);
```

### Changing the offset
You can change the offset by calling:
```java
rotationalSensor.setOffset(double offset);
```

You can also reset the current angle, which effectivly changes the current offset to a new value such that the angle will be identical to the new angle:
```java
rotationalSensor.resetAngle(double newAngle);
```

## We would like to hear from you
Do you have an idea for a helper class you would like us to add to the library?
Would you like that we will include other helpers?

We welcome you to contact us

TODO: add contact page link