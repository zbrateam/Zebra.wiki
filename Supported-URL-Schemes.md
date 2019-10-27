# Zebra
Zebra supports the following URL schemes:
- `zbra://home`: Opens the Home page of Zebra.
- `zbra://sources`: Opens the Sources tab of Zebra. 
  - Adding a repo using this key can be done by doing `zbra://sources/add/<repo url>`.  Example: `zbra://sources/add/https://repo.midnightchips.me`
- `zbra://packages`: Opens the Packages tab of Zebra.
  - Viewing a specific package can be done by appending the package ID `zbra://packages/<package ID>`.  Example: `zbra://packages/me.midnightchips.snapback`. If the user does not have the repo containing the package, the packages tab will be displayed instead.
  - `zbra://packages/packageID?source=sourceURL`: Opens Zebra, adds a source URL if not already added, then navigates to the packageID specified from that sourceURL.
- `zbra://search`: Opens the Search tab of Zebra.

***

# Cydia
Zebra also supports the following Cydia URL schemes:
- `cydia://home`: Opens Zebra to the Home Tab.
- `cydia://sources`: Opens Zebra to the Sources tab.
- `cydia://changes`: Currently just a stub.
- `cydia://installed`: Opens Zebra to the Packages tab.
- `cydia://package`: Same as Cydia implementation, opens Zebra to the specified package, as long as the repo containing the package is available on the user's device.
- `cydia://search`: Opens Zebra to the search bar.

Zebra also supports the Cydia Share API

***
# Sileo
There are no publicly exposed ways to open Sileo URL Schemes in Zebra, but if Zebra is the only app installed any `sileo://` call will open Zebra.