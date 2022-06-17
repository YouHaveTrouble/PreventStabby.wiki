# Setting up dependencies

Replace `VERSION` with latest version visible here: 
[![](https://jitpack.io/v/YouHaveTrouble/TogglePvP.svg)](https://jitpack.io/#YouHaveTrouble/TogglePvP)

## Maven

```xml
<repositories>
    <repository
        <id>jitpack.io</id>
	<url>https://jitpack.io</url>
    </repository>
</repositories>

<dependency>
    <groupId>com.github.YouHaveTrouble</groupId>
    <artifactId>TogglePvP</artifactId>
    <version>VERSION</version>
</dependency>
```

## Gradle

```gradle
allprojects {
    repositories {
        ...
        maven { url 'https://jitpack.io' }
    }
}

dependencies {
    implementation 'com.github.YouHaveTrouble:TogglePvP:VERSION'
}
```


# API Usage

For all API methods here you can provide a Player object or player UUID object.

API will be improved in the future, consistency not guaranteed between major versions!

### Set player's PvP toggle state

```java
TogglePvpAPI.setPvpEnabled(player, true);
```

### Get player's PvP toggle state

```java
boolean state = TogglePvpAPI.getPvpEnabled(player);
```

### Check if player can damage another player
The boolean at the end decides if the deny message should be sent to attacker in case they can't damage the victim.
```java

boolean canDamage = TogglePvpAPI.canDamage(playerAttacker, playerVictim, false);
```

### Check if player has login protection
This check is included in TogglePvpAPI#canDamage(), but in case you need to check for that specifically here's the method for that
```java
boolean hasloginProtection = hasLoginProtection(player);
```

### Check if player is in combat with other player
```java
boolean isInCombat = isInCombat(player);
```

### Check if pvp is currently forced. Enum value NONE means the PvP is not forced.
```java
Pvpstate pvpState = getForcedPvpState();
```

### Sets forced PvP state until server restart or changed with override command or this method.
```java
TogglePvpAPI.setForcedPvpState(PvpState newForcedPvpState);
```

# Events

### PlayerEnterCombatEvent

Called when player enters pvp combat. If cancelled, player will not be put in combat. Example use:

```java
@EventHandler(ignoreCancelled = true)
public void onPlayerJoin(PlayerEnterCombatEvent event) {
    // do stuff
}
```

### PlayerLeaveCombatEvent

Called when player leaves pvp combat. If cancelled, combat time will be refreshed for the combat time set in plugin config. Example use:

```java
@EventHandler(ignoreCancelled = true)
public void onPlayerJoin(PlayerLeaveCombatEvent event) {
    // do stuff
}
```