The following URL schemes are supported by Zebra:
- `zbra://home`: Opens the Home page of Zebra.
- `zbra://sources`: Opens the Sources tab of Zebra. 
  - Adding a repo using this key can be done by doing `zbra://sources/add/<repo url>`.  Example: `zbra://sources/add/https://repo.midnightchips.me`
- `zbra://packages`: Opens the Packages tab of Zebra.
  - Viewing a specific package can be done by appending the package ID `zbra://packages/<package ID>`.  Example: `zbra://packages/me.midnightchips.snapback`. If the user does not have the repo containing the package, the packages tab will be displayed instead.
  - `zbra://packages/packageID?source=sourceURL`: Opens Zebra, adds a source URL if not already added, then navigates to the packageID specified from that sourceURL.
- `zbra://search`: Opens the Search tab of Zebra.

As of Zebra 1.1, Zebra will not support the `cydia://` URL scheme or the `sileo://` authentication callback scheme.