# Autodarts Hook

![Options Screen](./screen.jpg)

## How to load locally
1. Open Chrome and go to `chrome://extensions`
2. Enable "Developer mode"
3. Click "Load unpacked" and select this folder
4. Open the page you want to observe (for example `https://play.autodarts.com/`) and open DevTools (F12) -> Console. 
You should see logs from the extension if activated.
If you want console logs enable in the options

## Options
 - "Listen incoming" / "Listen outgoing" control whether the extension attaches its message listeners for incoming/outgoing websocket events.
 - "Log incoming" / "Log outgoing" control whether captured messages are written to the developer console (useful for debugging).
 - "Exclude channels from console log" is a comma-separated list of channel prefixes (default `autodarts.friends`) that are not written to the developer console. It only affects logging; excluded messages are still forwarded to publishers.
 - Channel filtering has been removed from publishing. All captured messages are forwarded to configured publishers; consumers should perform any filtering they need.

## SignalR publishing
 - The extension can optionally publish captured websocket messages to a SignalR hub. In the Options page you'll find a "SignalR publishing" section where you can:
    - Enable/disable SignalR publishing
    - Configure the Hub URL
    - Set the Hub method name the extension will invoke for each message
    - Toggle publishing for incoming and/or outgoing messages independently   

## WebSocket publishing
 - Publish captured messages to a plain WebSocket server (useful for local clients).
 - This is the default publisher: WebSocket publishing is enabled out of the box with `ws://127.0.0.1:3333/` and incoming messages enabled. SignalR publishing is disabled by default.
 - The Options page includes a "WebSocket publishing" section where you can:
     - Enable/disable WebSocket publishing
     - Configure a WebSocket URL (e.g. `ws://localhost:3000/`)
     - Toggle publishing for incoming and/or outgoing messages independently
     - Test the connection and send a test message to verify the server receives relayed events
