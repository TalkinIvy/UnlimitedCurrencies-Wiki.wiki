# Custom Commands
Unlimited Currencies allows for the creation of custom commands for each currency you make. Each command offers the same sub-commands and arguments. We'll use CUSTOM_COMMAND when referring to the custom commands.

Each custom command has a custom permission. We'll use CURRENCY when referring to the custom permission.

* `/CUSTOM_COMMAND`
  * View your own balance for this currency.
  * **Permission:** unlimitedcurrencies.CURRENCY.balance _(unlocked by default)_
* `/CUSTOM_COMMAND <player>`
  * View another players balance for this currency.
  * **Permission:** unlimitedcurrencies.CURRENCY.balance.others
* `/CUSTOM_COMMAND send <player> <amount>`
  * Sends the specified player a certain amount of a currency.
  * **Permission:** unlimitedcurrencies.CURRENCY.send _(unlocked by default)_
* `/CUSTOM_COMMAND give <player> <amount>`
  * Give the specified player a certain amount of a currency.
  * **Permission:** unlimitedcurrencies.CURRENCY.give
* `/CUSTOM_COMMAND take <player> <amount>`
  * Takes a specific amount of a currency away from a player.
  * **Permission:** unlimitedcurrencies.CURRENCY.take
* `/CUSTOM_COMMAND reset <player>`
  * Sets a players currency balance to 0.
  * **Permission:** unlimitedcurrencies.CURRENCY.reset

# Main Command
As well as custom commands, you can also manage a players currency using the main command.

* `/unlimitedcurrencies reload`
  * Reloads the messages.yml, config.yml and currency config files.
  * **Permission:** unlimitedcurrencies.reload
* `/unlimitedcurrencies give <player> <amount> <currency>`
  * Gives the specified player a certain amount of a currency.
  * **Permission:** unlimitedcurrencies.give
* `/unlimitedcurrencies take <player> <amount> <currency>`
  * Takes a specific amount of a currency away from a player.
  * **Permission:** unlimitedcurrencies.take
* `/unlimitedcurrencies reset <player> <currency>`
  * Sets a players currency balance to 0.
  * **Permission:** unlimitedcurrencies.reset