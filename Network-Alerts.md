# What are Network Alerts?
Network Alerts are an extension of WPILib's `Alert` class. They automatically and periodically update the activation and message of an alert.

When using WPILib Alert, you must store each alert in its own variable and manually update its activation and message in
the periodic function. This leads to repetitive code, since you must manually update each alert periodically and store a variable for each one.

Network Alerts offers a simple ‘set-and-forget’ approach, in which the `NetworkAlertsManager` is responsible for updating and storing the alerts.
This leads to cleaner code and allows you to focus on more important tasks.

A single `NetworkPeriodicAlert` is just a WPILib alert, along with a message supplier, an activation supplier, and a `NetworkAlertsGroup`, 
to which it belongs. A `NetworkAlertsGroup` is just a replacement for the optional groupName of a WPILib Alert.

# Usage

## Preparations
To update all Network Alerts, add the following to your `robotPeriodic()` in `Robot.java`:
```java
NetworkAlertsManager.update();
```

> This updates all the Network Alerts that were added to `NetworkAlertsManager`

## Creating a Network Alert
To create a Network Alert, you first need to create a `NetworkAlertsGroup`, and then add the alert to it

To create a `NetworkAlertsGroup`, use:
```java
new NetworkAlertsGroup(String groupName);
```

> Tip: You can also create a subgroup using: `group.getSubGroup(String subGroupName)`

There is also a "default group", which you can access by using:
```java
NetworkAlertsGroup.defaultInstance;
```

> Using the default group is our personal preference, as it keeps all the Network Alerts in the same place on the Dashboard

You can then add a Network Alert to the group. When adding a Network Alert to a group, a `BooleanSupplier` representing the activation of the alert is returned:
```java
BooleanSupplier activation = group.addAlert(Supplier<String> messageSupplier, Supplier<String> activationSupplier, AlertType alertType);
```

For example:
```java
swerveAlertsGroup.addAlert(() -> "Gyro Is Disconnected!", () -> !isGyroConnected(), AlertType.kError);
```

You can also use group.add<Type>Alert() to add an alert of a specific type. For example:
```java
swerveAlertsGroup.addErrorAlert(() -> "Gyro Is Disconnected!", () -> !isGyroConnected());
```

# Alerts factory
We strongly encourage you to create (or use our) Alert Factory. An Alert Factory (or whatever you choose to call it) is a static helper class with methods that interpret different hardware vendors' error codes and "knows" how to create Network Alerts from them.

This is helpful because different hardware vendors use very different error codes, and you might need to translate those codes into meaningful alerts.

For example, this is our simple Alert Factory:
```java
package frc.robot.utils;

import java.util.function.BooleanSupplier;
import java.util.function.Supplier;

import com.ctre.phoenix6.StatusCode;
import com.revrobotics.REVLibError;
import com.revrobotics.spark.SparkBase.Faults;
import com.revrobotics.spark.SparkBase.Warnings;

import frc.lib.networkalerts.NetworkAlertsGroup;

public final class AlertsFactory {
    public static BooleanSupplier[] revMotor(NetworkAlertsGroup group ,Supplier<REVLibError> configErrorSupplier,
            Supplier<Warnings> warningSupplier, Supplier<Faults> errorSupplier, String prefix) {
        BooleanSupplier[] alertsActivations = new BooleanSupplier[3];
        alertsActivations[0] = revError(group, configErrorSupplier, prefix);
        alertsActivations[1] = sparkMaxWarning(group, warningSupplier, prefix);
        alertsActivations[2] = sparkMaxError(group, errorSupplier, prefix);
        return alertsActivations;
    }

    public static BooleanSupplier revError(NetworkAlertsGroup group, Supplier<REVLibError> errorSupplier, String prefix) {
        return group.addErrorAlert(() -> prefix + ": " + errorSupplier.get().name(), () -> errorSupplier.get().value != 0);
    }

    public static BooleanSupplier sparkMaxWarning(NetworkAlertsGroup group, Supplier<Warnings> warningSupplier, String prefix) {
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

    public static BooleanSupplier sparkMaxError(NetworkAlertsGroup group, Supplier<Faults> errorSupplier, String prefix) {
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

    public static BooleanSupplier phoenixWarning(NetworkAlertsGroup group, Supplier<StatusCode> statusSupplier, String prefix) {
        return group.addWarningAlert(() -> prefix + ": " + statusSupplier.get().getName(), () -> statusSupplier.get().isWarning());
    }

    public static BooleanSupplier phoenixError(NetworkAlertsGroup group, Supplier<StatusCode> statusSupplier, String prefix) {
        return group.addErrorAlert(() -> prefix + ": " + statusSupplier.get().getName(), () -> statusSupplier.get().isError());
    }

    public static BooleanSupplier[] phoenixMotor(NetworkAlertsGroup group, Supplier<StatusCode> statusSupplier, String prefix) {
        BooleanSupplier[] alertsActivations = new BooleanSupplier[2];
        alertsActivations[0] = phoenixWarning(group, statusSupplier, prefix);
        alertsActivations[1] = phoenixError(group, statusSupplier, prefix);
        return alertsActivations;
    }
}
```

Example of usage:
```java
REVLibError motorConfigError = motor.configure(motorConfig, ResetMode.kResetSafeParameters, PersistMode.kPersistParameters);
AlertsFactory.revMotor(NetworkAlertsGroup.defaultInstance, () -> motorConfigError, motor::getWarnings, motor::getFaults, "Funnel: Motor: ");
```

# Benefits of Using Network Alerts over WPILib Alert
* Eliminates manual periodic updates for alerts
* Reduces boilerplate code
* Keeps alert logic centralized and modular
* Makes the organization of the alerts cleaner

