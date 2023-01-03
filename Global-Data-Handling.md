This is a work in progress feature.

Global data handling will make proxy server be primary server to handle time changes. This allows all servers to finishing processing time changes and store top voters before resetting totals.

In order for this feature to work MySQL needs to be used to create another table to handle server communication. This can use the existing mysql settings (without opening another connection) or use different settings.

Benefits:
- Bungee will cache votes during time changes
- TopVoter rewards should all be given out
- TopVoter information will all be stored correctly if enabled