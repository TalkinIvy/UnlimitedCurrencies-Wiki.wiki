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

*Example:*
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