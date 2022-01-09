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

If you got this far then configure your `custom.group` now: <br>
- `easytls cf cg foo-bar`

Easy-TLS also has short options such as `cf` for `config`, see `easytls help abb` for a full list.

**Configuration elements**:
- [**Configure temporary directory**](https://github.com/TinCanTech/easy-tls/wiki/temporary-directory)
- [**Configure Custom Group**](https://github.com/TinCanTech/easy-tls/wiki/custom-group)
