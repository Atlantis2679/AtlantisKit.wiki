# What are Periodic Alerts?
Periodic Alerts are an extension of WPILib's `Alert` class. They automatically and periodically update the activation and message of an alert.

When using WPILib's `Alert`, you must store each alert in its own variable and manually update its activation and message periodically. This leads to repetitive code and can easily become a nightmare to keep track of (for example - if you forgot to update the activation of one alert, it will not be updated at all).

Periodic Alerts offers a simple ‘set-and-forget’ approach to alerts, in which the `PeriodicAlertsManager` is responsible for updating and storing all of the alerts. You can just add alerts to the manager once, and it will take care of updating them for you.
This leads to cleaner code and allows you to focus on more important tasks than making sure that all of the alerts are update correctly.

# Usage

## Preparations
To update Periodic Alerts, add the following to your `robotPeriodic()` in `Robot.java`:
```java
PeriodicAlertsManager.update();
```

> This update all the `PeriodicAlert`s that were added to `PeriodicAlertsManager`

## Creating a Periodic Alert Using Alert Groups
Alerts are always added to a specific group. In WPILib's `Alert` class, you pass it as an optional string in the constructor. With Periodic Alerts, however, you need to create an instance of the group, or just use the default one (called "PeriodicAlerts"):
```java
new PeriodicAlertsGroup(String groupName);
PeriodicAlertsGroup.defaultInstance;
```
> Tip: You can also create a sub-group using: `group.getSubGroup(String subGroupName)`

Then, just call one of the methods for the alert type you want: `addErrorAlert`, `addWarningAlert`, or `addInfoAlert`. For example:
```java
swerveAlertsGroup.addErrorAlert(() -> "Gyro Is Disconnected!", () -> !isGyroConnected());
```
These methods will also return a `BooleanSupplier` of whether the alert is active.

> You can also use the generic `addAlert` method and pass it the `AlertType` as a parameter.

# Alerts factory
We strongly encourage you to create (or use our own) Alerts Factory. An Alerts Factory is a static helper class with methods that interpret different hardware vendors' error codes (or anything else you may want to interpret) and "knows" how to create Periodic Alerts from them.

This is helpful because different hardware vendors use very different error codes, and you might need to translate those codes into meaningful alerts.

For example, this is our (simple) Alerts Factory.
```java
package frc.robot.utils;

import java.util.function.BooleanSupplier;
import java.util.function.Supplier;

import com.ctre.phoenix6.StatusCode;
import com.revrobotics.REVLibError;
import com.revrobotics.spark.SparkBase.Faults;
import com.revrobotics.spark.SparkBase.Warnings;

import team2679.atlantis.kit.periodicalerts.PeriodicAlertsGroup;

public final class AlertsFactory {
    /*
       This will add all the different alert that a rev motor can generate, and return an array of their activations
       (The order of the array is the order of the parameters)
    */
    public static BooleanSupplier[] revMotor(PeriodicAlertsGroup group, Supplier<REVLibError> configErrorSupplier,
            Supplier<Warnings> warningSupplier, Supplier<Faults> errorSupplier, String prefix) {
        BooleanSupplier[] alertsActivations = new BooleanSupplier[3];
        alertsActivations[0] = revError(group, configErrorSupplier, prefix);
        alertsActivations[1] = sparkMaxWarning(group, warningSupplier, prefix);
        alertsActivations[2] = sparkMaxError(group, errorSupplier, prefix);
        return alertsActivations;
    }

    /* This will add a `REVLibError` alert and return the alert's activation */
    public static BooleanSupplier revError(PeriodicAlertsGroup group, Supplier<REVLibError> errorSupplier, String prefix) {
        return group.addErrorAlert(() -> prefix + ": " + errorSupplier.get().name(), () -> errorSupplier.get().value != 0);
    }


    /* This will add a spark max (rev) warning alert and return the alert's activation */
    public static BooleanSupplier sparkMaxWarning(PeriodicAlertsGroup group, Supplier<Warnings> warningSupplier, String prefix) {
        Supplier<String> messageSupplier = () -> {
          String message = prefix + ": ";
          Warnings warning = warningSupplier.get();
          if (warning.brownout) message += "brownout, ";
          if (warning.escEeprom) message += "escEeprom, ";
          if (warning.extEeprom) message += "extEeprom, ";
          if (warning.hasReset) message += "hasReset, ";
          if (warning.other) message += "other, ";
          if (warning.overcurrent) message += "overcurrent, ";
          if (warning.sensor) message += "sensor, ";
          if (warning.stall) message += "stall, ";
          return message;
        };
        return group.addWarningAlert(messageSupplier, () -> warningSupplier.get().rawBits != 0);
    }

    /* This will add a spark max (rev) error alert and return the alert's activation */
    public static BooleanSupplier sparkMaxError(PeriodicAlertsGroup group, Supplier<Faults> errorSupplier, String prefix) {
        Supplier<String> messageSupplier = () -> {
          String message = prefix + ": ";
          Faults error = errorSupplier.get();
          if (error.can) message += "can, ";
          if (error.escEeprom) message += "escEeprom, ";
          if (error.firmware) message += "firmware, ";
          if (error.gateDriver) message += "gateDriver, ";
          if (error.motorType) message += "motorType, ";
          if (error.other) message += "other, ";
          if (error.sensor) message += "sensor, ";
          if (error.temperature) message += "temperature, ";
          return message;
        };
        return group.addErrorAlert(messageSupplier, () -> errorSupplier.get().rawBits != 0);
    }

    /* This will add a warning phenix alert and return alert's activation */
    public static BooleanSupplier phoenixWarning(PeriodicAlertsGroup group, Supplier<StatusCode> statusSupplier, String prefix) {
        return group.addWarningAlert(() -> prefix + ": " + statusSupplier.get().getName(), () -> statusSupplier.get().isWarning());
    }

    /* This will add an error phenix alert and return alert's activation */
    public static BooleanSupplier phoenixError(PeriodicAlertsGroup group, Supplier<StatusCode> statusSupplier, String prefix) {
        return group.addErrorAlert(() -> prefix + ": " + statusSupplier.get().getName(), () -> statusSupplier.get().isError());
    }

    /*
       This will add all the different alert that a phoenix motor can generate, and return an array of their activations
       (The order of the array is the order of the parameters)
    */
    public static BooleanSupplier[] phoenixMotor(PeriodicAlertsGroup group, Supplier<StatusCode> statusSupplier, String prefix) {
        BooleanSupplier[] alertsActivations = new BooleanSupplier[2];
        alertsActivations[0] = phoenixWarning(group, statusSupplier, prefix);
        alertsActivations[1] = phoenixError(group, statusSupplier, prefix);
        return alertsActivations;
    }
}
```

## Example of usage
```java
REVLibError motorConfigError = motor.configure(motorConfig, ResetMode.kResetSafeParameters, PersistMode.kPersistParameters);
AlertsFactory.revMotor(PeriodicAlertsGroup.defaultInstance, () -> motorConfigError, motor::getWarnings, motor::getFaults, "Funnel: Motor: ");
```