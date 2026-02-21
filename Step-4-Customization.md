# Customizing your Pwnagotchi
You might want to customize your Pwnagotchi to make it more personal. You can do this by changing the theme, adding plugins, or even creating your own plugins.

# PwnDroid
This is an [Android app](https://play.google.com/store/apps/details?id=com.pwnagotchi.pwndroid) that allows you to share your phone's GPS with 1 or more Pwnagotchi. To install the plugin run the following command:

### Installing the plugin can be done by running:
```bash
sudo pwnagotchi plugins update
sudo pwnagotchi plugins install pwndroid
```

### Upgrading the plugin can be done by running:
```bash
sudo pwnagotchi plugins update
sudo pwnagotchi plugins upgrade pwndroid
```

### Configuration
```toml
main.plugins.pwndroid.enabled = true
main.plugins.pwndroid.display = false # show coords on display
main.plugins.pwndroid.display_altitude = false # show altitude on display
```

# BT-Tethering
If you want to use your Pwnagotchi on the go, you can use a Bluetooth tethering connection. This way you can connect to the internet without needing a Wi-Fi connection.

For a detailed description of all the options, click [here](https://github.com/wsvdmeer/pwnagotchi-plugins/tree/main/bt-tether-helper)

```toml
[main.plugins.bt-tether-helper]
enabled = true  # Enable the plugin

# Display Settings
show_on_screen = true  # Master switch: enable/disable all on-screen display (default: true)
show_mini_status = true  # Show compact mini status indicator (single letter) (default: true)
mini_status_position = null  # Position [x, y] for mini status (null = auto top-right)
show_detailed_status = true  # Show detailed status line with IP (default: true)
detailed_status_position = [0, 82]  # Position for detailed status (default: [0, 82])

# Auto-Reconnect Settings
auto_reconnect = true  # Automatically reconnect when connection drops (default: true)
reconnect_interval = 60  # Check connection every N seconds (default: 60)
reconnect_failure_cooldown = 300  # Cooldown after max failures in seconds (default: 300 = 5 minutes)

# Discord Notifications (Optional)
discord_webhook_url = "https://discord.com/api/webhooks/YOUR_WEBHOOK_URL"  # Send IP notifications to Discord (optional)
```

# PiSugarX
Be sure to read their [documentation](https://github.com/PiSugar/PiSugar/wiki) before you start, so you know the basics about PiSugar.

Power Manager is no longer needed to make the plugin work, you can optionally install it to manage your battery.

**_Previous: [Configuration](https://github.com/jayofelony/pwnagotchi/wiki/Step-3-Configuration)_**
