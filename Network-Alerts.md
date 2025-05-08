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

> Using the default group is our personal prefrence, as it keeps all the Network Alerts in the same place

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
it later to the manager, although we don't recommend you do
## Alerts factory
We strongly encorage you to create your own (or use our) Alert Factory. An Alert Factory (or whaterver you will like
to call it), is a static helper class, that contains methods to that considers diffrent error codes from diffrent
hardware vendors and create Network Alerts from them.

For example, this is a simple Alert Factory we use:
TODO: add alert factory

