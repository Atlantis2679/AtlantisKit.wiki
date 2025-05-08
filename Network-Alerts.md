# What are Network Alerts?
Network Alerts are an extension of WPILIB Alert. They are used to periodically update automatically the
activation and message of an alert. The are useful when you need to handle a large number of alerts
that need to be updated periodically. All Network Alerts return there activation supplier when added, for your convenience.

# Usage

## Preparations
To update Network Alerts, you add the following to your `robotPeriodic()` in `Robot.java`:
```java
NetworkAlertsManager.update();
```

> This updates all the Network Alerts that were added to `NetworkAlertsManager`

## Creating a Network Alert
In order to create a Network Alert, you have two options. You can either let a `NetworkAlertsGroup`
create a Network Alerts for you, or you can do it yourself by creating a new `NetworkPeriodicAlert`,
and then add it to `NetworkAlertsManager`. We recommend using the first option.

### Using NetworkAlertsGroup
To create a `NetworkAlertsGroup`, use:
```java
new NetworkAlertsGroup(String groupName);
```

> Tip: you can also create a sub group using: `group.getSubGroup(String subGroupName)`

You can then create a simple Network Alert in the group, as following:
```java
group.addAlert(Supplier<String> messageSupplier, Supplier<String> activationSupplier, AlertType alertType);
```

For example:
```java
swerveAlertsGroup.addAlert(() -> "Gyro Is Disconnected!", () -> !isGyroConnected(), AlertType.kError);
```

You can also use group.add{type}Alert() to add an alert in a specific type. For example:
```java
swerveAlertsGroup.addErrorAlert(() -> "Gyro Is Disconnected!", () -> !isGyroConnected());
```

There is also a "default group", which you can access by using:
```java
NetworkAlertsGroup.defaultInstance;
```

> Using the default group is our personal prefrence, as it keeps all the Network Alerts in the same place on the Dashborad

### Creating a NetworkPeriodicAlert
To create a `NetworkPeriodicAlert`, use:
```java
new NetworkPeriodicAlert(NetworkAlertsGroup group, Supplier<String> messageSupplier, Supplier<String> activationSupplier, AlertType alertType);
```

For example:
```java
NetworkPeriodicAlert alert = new NetworkPeriodicAlert(NetworkAlertsGroup.defaultInstance, () -> "Motor overheat!", this::motorOverheat, AlertType.kWarning);
```

And then add it to the manager as following:
```java
NetworkAlertsManager.addNetworkPeriodicAlert(alert);
```

> This option might be useful in scenarios where you want to create a Network Alert and only add
it later to the manager, although we don't recommend you do that

# Alerts factory
We strongly encorage you to create (or use our's) an Alert Factory. An Alert Factory (or whaterver you will like
to call it), is a static helper class, that contains methods to that considers diffrent error codes from diffrent
hardware vendors and "knows" how to create Network Alerts from them.

For example, this is a simple Alert Factory we use:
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
