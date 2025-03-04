> [!NOTE]
> The following is for an enterprise deployment of the add-on,
> and not relevant for normal users.

The add-on allows settings default values for the options via managed storage.

> [!IMPORTANT]
> If you are not already familiar with managed storage,
> the following sites provide some general information about managed storage and
> how to provision it:
>
> - [Provisioning managed storage](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/storage/managed#provisioning_managed_storage)
> - <https://github.com/thunderbird/policy-templates>

Default values of options are defined by setting a value to the internal name of a setting.

Currently there is no overview of the internal option names outside the code.
Use one of the following ways to get the names:

- Look at `content/options.html`, the `data-pref` attributes contain the internal names of the options.
- Look at the code in `modules/preferences.mjs.js`.
- Change the values in the add-on, inspect the add-on and take a look at the *Extension Storage*.
  See also <https://extensionworkshop.com/documentation/develop/debugging/#debugging-storage>.

A minimal `policies.json` example using the 3rdparty enterprise policy:

```json
{
  "policies": {
    "3rdparty": {
      "Extensions": {
        "dkim_verifier@pl": {
          "arh.read": true,
          "dns.nameserver": "1.1.1.1"
        }
      }
    }
  }
}
```
