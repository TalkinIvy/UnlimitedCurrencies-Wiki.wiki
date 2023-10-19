Unlimited Currencies allows you to create an unlimited amount of currencies, all done via a config system. This wiki page will go over everything you need to know about creating your first currency.

# Creating a Currency
Creating a currency is really easy. Upon first loading the plugin on your server, an example currency config will be created at `/plugins/UnlimitedCurrencies/virtual/coins.yml`, you can copy this config and create a new file inside the `/virtual` directory, pasting the `coins.yml` file contents into it and then you can start configuring your currency. You can safely remove/edit the existing `coins.yml` file.

Alternatively, a copy of the `coins.yml` currency config will be provided at the bottom of this wiki page.

# Configuring Your Currency
This section of the wiki will outline each config section and their keys. Every part outlined below should be put into the same file when configuring a single currency, click here to view what the entire config should look like together.

## Currency Section
Each field goes under the `currency:` section.

### name:
This field acts as the identifier for your currency and will be used when displaying the name of your currency in messages and elsewhere.

*Example:*
```yaml
name: coins
```

### symbol:
This field will allow you to change the display symbol of the currency which can be used in messages and also in a PlaceholderAPI placeholder.
If you don't want a symbol in your config, just set it to `''`.

*Examples:*
```yaml
symbol: $
symbol: '' # to disable the symbol
```

### minimum:
This field will set the minimum balance that a player can have with this currency, so, if set to 0 then a players balance for this currency cannot go below 0. This can be changed to any negative or positive number.

*Example:*
```yaml
minimum: 0
```

### maximum:
Just like the minimum field, this field will set the maximum balance that a player can have with this currency. For example, if you set it to 1,000 then a players balance cannot exceed 1,000 for that currency.

*Example:*
```yaml
maximum: 1000000000000
```

### start_amount:
This field will set the amount of that currency a player will receive when they join the server for the first time. Ensure it's set to a number that's above the minimum value and below the maximum value.

*Example:*
```yaml
start_amount: 10
```

**Full currency section:**
```yaml
currency:
  name: coins
  symbol: $ # Set the symbol to '' if you want to disable it.
  minimum: 0
  maximum: 1000000000000
  start_amount: 10 # Determines how much of this currency a player gets when they first join the server. Set to 0 to disable.
```

## Commands Section
Each field goes under the `commands:` section. 

When creating a command, you must restart the server in order for it to be registered and usable.

### Commands list
Under the commands section, you'll list out all the custom commands you want for this currency - an unlimited amount of custom commands can be set. These commands let players view their balance and send currency between one another (sends X currency from their balance to another players balance for that currency). Server admins can also give, take and reset currencies for players.

*Example:*
```yaml
- coins # will be usable as /coins in game
- coin # will be usable as /coin in game
```

**Full currency section:**
```yaml
# You can create an unlimited amount of custom commands that will be registered on the server.
# The server must be restarted in order for the commands to work.
commands:
- coins
- coin
```

## Player Feedback Section
Each field goes under the `player_feedback:` section.

Player feedback is the actions that are sent to a player when they gain or lose a currency. There's a whole lot of different fully configurable types of player feedback and each of them can be turned on or off at anytime. You can also safely remove the entire `player_feedback` section from your currency config if you wish to not use any of it.

### falling_hologram:
The falling hologram player feedback will spawn a hologram in front of the player when they gain or lose currency. Once spawned, this hologram will fall to the ground.

You can turn the hologram that appears when you gain currency and/or lose currency on and off. You can also change both of the contents of the hologram as you please. Use the placeholder `%amount%` to display how much of the currency they gained/lost.

**Note:** In order for this player feedback mechanic to work, you need to have the [DecentHolograms](https://www.spigotmc.org/resources/decentholograms-1-8-1-20-2-papi-support-no-dependencies.96927/) plugin installed on your server, otherwise the holograms will not show up.

*Example:*
```yaml
falling_hologram:
  gain_enabled: true
  gain_hologram: '&6&l+%amount%'
  lose_enabled: true
  lose_hologram: '&c&l-%amount%'
```

### action_bar:
The action bar will be sent to a player when they gain or lose a currency for a specific amount of configurable time.

You can turn the action bar that appears when you gain currency and/or lose currency on and off. You can also change both of the contents of the action bar as you please. Use the placeholders `%amount%` to display the amount gained/lost and `%currency%` to display the name of the currency.

*Example:*
```yaml
  action_bar:
    gain_enabled: true
    gain_output: <gold><b>+%amount% %currency%</b>
    lose_enabled: false
    lose_output: <red><b>-%amount% %currency%</b>
    display_duration: 2
```

### sounds:
The sounds system in Unlimited Currencies is fully customisable. You can send a list of sounds to a player when they gain or lose a currency, these sounds can also be delayed so it'll wait a few seconds before playing the next sound in the list, meaning you can almost create custom sounds. The volume and pitch of each sound can also be changed.

You can turn the sounds played when gaining and/or losing currency on and off.

When adding sounds to the list, you'll format it in the following way:
* `[SOUND_NAME] <VOLUME> <PITCH> <WAIT_TAG>`

So it'd look something like this:
* `[BLOCK_ANVIL_BREAK] 1 0 <wait:0.5>`

In this case a BLOCK_ANVIL_BREAK sound will play at a volume of 1 (default volume) and a pitch of 0 (default pitch). Adding <wait:#> (# = seconds) at the end will cause the next sound in the list to be played X seconds after that sound is played.

*Example:*
```yaml
  sounds:
    cooldown: 1
    gain_enabled: true
    # [SOUND_NAME] (VOLUME) (PITCH) <WAIT_TAG>
    # Adding <wait:#> to the end of a sound will make it so it waits X seconds before playing the next sound in the list
    gain:
    - '[BLOCK_ANVIL_BREAK] 1 0 <wait:0.5>' # this will wait 0.5 seconds before playing the next sound
    - '[ITEM_ARMOR_EQUIP_DIAMOND] 1 0 <wait:0.25>'
    - '[ENTITY_PLAYER_LEVELUP] 1 2'
    lose_enabled: false
    lose:
    - '[BLOCK_ANVIL_BREAK] 1 0 <wait:0.5>'
    - '[BLOCK_WOODEN_BUTTON_CLICK_OFF] 1 0 <wait:0.25>'
    - '[BLOCK_WOODEN_BUTTON_CLICK_OFF] 2 0.5'
```

### particles:
The particles system works just like the sounds system outlined above. You can list out particles that spawn when a player gains or loses a currency, optionally you can delay particles from spawning, so it waits a few seconds before spawning the next particle in the list allowing you to create almost custom particles.

When you're adding a particle to the list, you can specify the location at which it's spawned (which is relative to the location of the player), you can set the amount of particles to be spawned, the radius in which they're all spawned (relative to the location you set) and the speed at which they spawn.

You can turn the particles spawned when gaining and/or losing currency on and off.

When adding particles to the list, you'll format it in the following way:
* `[SOUND_NAME] (LOCATION X, Y & Z) (AMOUNT) (RADIUS) (SPEED) <WAIT_TAG>`

So it'd look something like this:
* `[CRIT] ~ ~ ~ 5 2 0.01 <wait:1>`

In this case, CRIT is the particle to spawn, ~ ~ ~ is the location (which just means keep it at the exact location of the player), then we're going to spawn 5 particles in a radius of 2 blocks around the location and they'll spawn at a speed of 0.01 (which is slow). Then, we have a wait tag (<wait:#> # = seconds) which means it'll wait X seconds before spawning the next particle in the list.