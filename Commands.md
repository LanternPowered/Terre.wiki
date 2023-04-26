There is currently only one builtin command that is provided by the proxy itself.

The following command allows you to connect to a specific server on the proxy. The `server-name` refers to the name configured in the `config.yaml` (e.g. lobby and survival in the default config). 
```
/connect <server-name>
```

## Permissions
```
# Allows you to /connect to all servers unless overridden for a specific server
terre.command.connect
# Allows you to /connect to a specific server
terre.command.connect.<server-name>
```