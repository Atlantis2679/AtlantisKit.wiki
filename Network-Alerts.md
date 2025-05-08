# What are Network Alerts?
Network Alerts are an extension of WPILIB Alert. They are used to periodically update automatically the
activation and message of an alert. The are useful when you need to handle a large number of alerts
that need to be updated periodically.

# Basic usage
### Preparations
To update Network Alerts, you add the following to your `robotPeriodic()` in `Robot.java`:
```java
NetworkAlertsManager.update();
```

> This updates all the Network Alerts that were added to `NetworkAlertsManager`
### Creating an alert
In order to create a Network Alert, you need to add it to a `NetworkAlertGroup`, as follows:
```java
group.addAlert(messageSupplier, activationSupplier, alertType);
```
For example:
```java
swerveAlertsGroup.addAlert(() -> "Gyro Is Disconnected!", () -> !isGyroConnected(), AlertType.kError);
```
You can also use group.add{type}Alert() to add an alert in a specific type. For example:
```java
swerveAlertsGroup.addErrorAlert(() -> "Gyro Is Disconnected!", () -> !isGyroConnected());
```
