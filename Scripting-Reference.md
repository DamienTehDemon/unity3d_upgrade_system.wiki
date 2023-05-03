# How to interact
You should use the UpgradeSystem and put it on a gameobject in your scene.

## Unity Events
There are unity events for every modification that happens.
* Buff Added.
* Buff Removed
* Debuff Added.
* Debuff Removed.
* Upgrade Added.
* Upgrade Removed.
* Upgrades Changed.

## Exceptions

### StatisticNotFoundException
This is thrown when a statistic is not found by its name.

### UpgradeNotFoundException
This is thrown when a upgrade is not found by its name or when you try to remove a upgrade that is not currently in use.

## Methods Available
These are the methods available to be used on the UpgradeSystem class.
### GetAllUpgrades()
Returns all of the upgrades that are loaded into the upgrade system currently.

### GetCurrentUpgrades()
Gets the upgrades that the system says are currently in use.

### GiveUpgrade(string upgradeName)
Adds the upgrade to the ones currently in use by name.

### RemoveUpgrade(string upgradeName)
Removes the upgrade from the ones currently in use by name.

### GetStatistics()
Returns all the statistics based on the upgrades currently in use.

### GetStatisticValue(string statisticName)
Returns the value of a given statistic based on upgrades currently in use.

### Buff(string statisticName, int amount, int timeInMs)
Applies a buff on the given statistic for the given amount , and last as long as the given amount of time.

### Deuff(string statisticName, int amount, int timeInMs)
Applies a debuff on the given statistic for the given amount , and last as long as the given amount of time.