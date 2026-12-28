---
title: "bcp_server: Config Reference"
---

# bcp_server: Config Reference

--8<-- "config_section.md"

| Valid in | |
|-----|:----:|
|[machine](instructions/machine_config.md) config files |**NO** :no_entry_sign:|
|[mode](instructions/mode_config.md) config files|**NO** :no_entry_sign:|

The `servers:` setting in your `bcp:` section of your config is where
you configure listeners for incoming BCP connections.

## Required settings

The following sections are required in the `bcp_server:` section of your
config. Each BCP server entry must have a name; you can reuse the default name `url_style` or provide any other name.

Note, if you use some other name then the default (`localhost:5051`), then that default will still be active. if you try to use this port with a different configuration entry then you may run into an `address already in use` error.

### type:

Single value, type: `string`.

The class to implement the transport. Use
`mpf.core.bcp.bcp_socket_client.BCPClientSocket` to use the standard MPF
BCP protocol.

## Optional settings

The following sections are optional in the `bcp_server:` section of your
config. (If you don't include them, the default will be used).

### ip:

Single value, type: `string`.

The IP to bind the server on. You can use
`ip: 0.0.0.0` and MPF will listen for incoming connections on all network
interfaces.

### port:

Single value, type: `integer`. Default: `5051`

The port to listen for incoming connections.

## Related How To guides

* [The MPF Unity BCP Server](../mc/unity_bcp_server.md)
* [Creating your own Media Controller](../mc/creating_your_own.md)
