## Obtaining HeatHub secret key

Before starting you will need to obtain the system secret from your Wiser HeatHub:

1. Press the 'setup' button on your HeatHub.
    * The setup light should start blinking.
2. Connect to the temporary WiFi network that the HeatHub creates (it should be called `WiserHeatXXX`).
3. Open the setup URL in a browser or REST client: http://192.168.8.1/secret/
4. Copy the long key that is shown.
5. Press the 'setup' button again.
    * The setup light should return to normal.

## HeatHub address

The plugin should auto-detect the address of your HeatHub the same way as the official app. If it cannot find your HeatHub you can manually set the address by selecting **Manual HeatHub Address** from the settings page (or setting `overrideAddress` in `config.json`).
