# Configuration.

Use `./easytls config` to see your configuration.

Default:
```
ca.id = 
custom.group = 
auto.check = on
inline.metadata = on
inline.hardware = off
custom.openvpn = 
```

To set your **CA-ID** use `./easytls save-id`

Note: `easytls` will attempt to save your CA-ID during `init-tls`. Once CA-ID is set it cannot be changed.

To set `auto-check = off` use: `./easytls config auto.check off`