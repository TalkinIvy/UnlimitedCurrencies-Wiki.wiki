# Custom Permissions
Unlimited Currencies custom permissions come from the [custom commands](https://github.com/TalkinIvy/UnlimitedCurrencies-Wiki/wiki/Commands#custom-commands) feature for currencies. When you create a custom command, it'll also create some permissions for each command.

When using a custom permission you must enter the name of the currency you want the permission to be used for, we'll use CURRENCY when referring to this.

* `unlimitedcurrencies.CURRENCY.balance`
  * Gives access to viewing your balance for a currency.
  * **Default:** Everyone
* `unlimitedcurrencies.CURRENCY.balance.others`
  * Gives access to viewing other players balances for a currency.
  * **Default:** OP
* `unlimitedcurrencies.CURRENCY.give`
  * Gives access to giving players a currency.
  * **Default:** OP
* `unlimitedcurrencies.CURRENCY.take`
  * Gives access to taking a currency from players.
  * **Default:** OP
* `unlimitedcurrencies.CURRENCY.reset`
  * Gives access to resetting a players balance for a currency.
  * **Default:** OP

# Main Permissions
These permissions pertain to the main command, as well as other random permissions.

* `unlimitedcurrencies.*`
  * Gives access to all the /unlimitedcurrencies commands.
  * **Default:** OP
* `unlimitedcurrencies.reload`
  * Gives access to reloading the messages.yml, config.yml and currency config files.
  * **Default:** OP
* `unlimitedcurrencies.give`
  * Gives access to giving currencies.
  * **Default:** OP
* `unlimitedcurrencies.take`
  * Gives access to taking currencies.
  * **Default:** OP
* `unlimitedcurrencies.reset`
  * Gives access to resetting currency balances.
  * **Default:** OP
  