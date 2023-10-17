This wiki page pertains to the `config.yml` and `messages.yml` files. If you want information on how the currencies config works, please go to the currencies wiki page.

# config.yml
The config.yml file lets you edit various settings for the Unlimited Currencies plugin such as changing the storage type and setting up MySQL credentials. If you want more information on setting up the different storage types, click here.

This is the default config.yml
```yaml
# UNLIMITED CURRENCIES by TalkinIvy
# Configuring the config.yml file
#
# Not quite sure how this file works? Head to the wiki to find out more information.
# Config file: https://github.com/TalkinIvy/UnlimitedCurrencies-Wiki/wiki/Configs#configyml

storage:
  # You can seamlessly change the storage type to either locally stored data or data stored on MySQL.
  # Once changed, just restart the server and all data will start being stored on your chosen storage type.
  #
  # Any existing data will not be transferred when you switch between storage types. Existing data also
  # will not be reset if you switch between types.
  #
  # Available types: LOCAL and MYSQL
  type: LOCAL # It's recommended to restart the server once changing this

  mysql: # Only fill this section out if you've set the storage type above to MYSQL
    address: localhost
    port: '3306'
    database: database_name
    username: username
    password: password
```

# messages.yml
The messages.yml file allows you to change the various messages that the Unlimited Currencies plugin will output in game, such as the send and receive messages of currencies, the balance messages, etc.

Right now, Unlimited Currencies does not support language localization so the messages.yml file is the only file that allows you to edit messages. We do plan on adding localization support in the future. If you're interested in translating Unlimited Currencies to another language, please join our Discord and speak to TalkinIvy.

This is the default messages.yml
```yaml
# UNLIMITED CURRENCIES by TalkinIvy
# Configuring the messages.yml file
#
# Not quite sure how this file works? Head to the wiki to find out more information.
# https://github.com/TalkinIvy/UnlimitedCurrencies-Wiki/wiki/Configs#messagesyml

general:
  no_permission: <red>You do not have permission to do that.
  invalid_player: <red>That player is not online.
  invalid_number: <red>You must enter a valid number.
  invalid_currency: <red>The currency you entered does not exist.

commands:
  currency:
    usage: '<red>Usage: /%command% <give|take|reset|send> [player] [amount]'
    balance: <b><color:#fca103>[%currency_uppercase%]</b> <color:#fcdca4>You have
      <color:#fad65f><b>%symbol%%balance%</b> <color:#fcdca4>%currency%.
    balance_other: <b><color:#fca103>[%currency_uppercase%]</b> <color:#fad65f>%player_name%
      <color:#fcdca4>has <color:#fad65f><b>%symbol%%balance%</b> <color:#fcdca4>%currency%.
    max_currency:
      sender: <red>You can't add more %currency% to %player_name% as they are at the
        maximum amount allowed.
      target: <red>%amount% %currency% couldn't be given to you as you are at the
        maximum amount allowed.
    min_currency:
      sender: <red>You can't take more %currency% from %player_name% as they are at
        the minimum amount allowed.
      target: <red>%amount% %currency% couldn't be taken from you as you are at the
        minimum amount allowed.
    give:
      sender: <b><color:#fca103>[%currency_uppercase%]</b> <color:#fcdca4>You gave
        <color:#fad65f>%player_name% <b>%amount%</b> %currency%<color:#fcdca4>.
      target: <b><color:#fca103>[%currency_uppercase%]</b> <color:#fcdca4>You received
        <color:#fad65f><b>%amount%</b> %currency%<color:#fcdca4>.
    take:
      sender: <b><color:#fca103>[%currency_uppercase%]</b> <color:#fcdca4>You took
        <color:#fad65f><b>%amount%</b> %currency% <color:#fcdca4>from <color:#fad65f>%player_name%<color:#fcdca4>.
      target: <b><color:#fca103>[%currency_uppercase%]</b> <color:#fad65f><b>%amount%</b>
        %currency% <color:#fcdca4>were taken from you.
    reset:
      sender: <b><color:#fca103>[%currency_uppercase%]</b> <color:#fcdca4>You reset
        <color:#fad65f>%player_name%'s %currency%<color:#fcdca4>.
      target: <b><color:#fca103>[%currency_uppercase%]</b> <color:#fcdca4>Your %currency%
        balance was reset.
    send:
      self: <red>You can't send %currency% to yourself.
      fail: <red>You don't have enough %currency% to send.
      sender: <b><color:#fca103>[%currency_uppercase%]</b> <color:#fcdca4>You sent
        <color:#fad65f>%player_name% <b>%amount%</b> %currency%<color:#fcdca4>.
      target: <b><color:#fca103>[%currency_uppercase%]</b> <color:#fad65f>%player_name%
        <color:#fcdca4>sent you <color:#fad65f><b>%amount%</b> %currency%<color:#fcdca4>.

  ultimate_currencies:
    reload: <green>Reloaded all Ultimate Currencies config files.
```