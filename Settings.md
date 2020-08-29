# Server preferences
As `server` settings we have those:
 - Server 'name' (just in case you want show it in the client side)
 - HTTP server enabled (disabled by default)
 - HTTP and WebSocket ports
 - Hours to auto-unsubscribe from submissions
 - "Scanners" (or priorities): different poll rates levels
 - Logging enabled or not (adjustable options)
 - IFTTTT enabled or not, and its respectively WebHooks API key

## Default settings
 - Server name: `Subscriddit Server`
 - HTTP enabled: `false`
 - HTTP port: `3000`
 - WS port: `8080`
 - Hs to auto-unsub: `72`
 - Logs enabled: `true`
 - Save log to file: `true`
 - Notifications through WS: `true`
 - Scanners: `[true, 2, 10], [true, 24, 30], [true, 72, 120]`
 - IFTTT enabled: `false`
 - IFTTT WebhooksKey: `empty`

# Client preferences
At the moment, the `client` should only handle its own settings: the connection address (which default is `localhost:8080`) or others preferences that are related to the `client` side only. This is expected to change and add the option to change some `server` settings remotely so that the `client` can handle it too (but, that is not the case right now).