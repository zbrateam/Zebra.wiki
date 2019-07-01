# Featuring
Zebra supports featuring packages from your repository as shown below.

<img src="https://imgur.com/nHwDIN6.png" width="250">

In order to have the featured banners appear, you need to create a file called `sileo-featured.json` on the root of your repo. For example `https://repo.chariz.io/sileo-featured.json`. We have elected to use the preexisting banners rather than using a different name to put less of a workload on the repository owners and to maintain compatibility with other package managers.

In order for the repo to have a featured package you must provide the following information in the json:
- `itemSize`: with the width and height you would like the cell to be.
- `banners` array: containing:
   - `url`: with the url to the cells image.
   - `title`: with the desired cell name.
   - `package`: the bundle ID of the desired package.

Optional keys:
- `hideShadow`
- `itemCornerRadius`

Not Needed:
- `class`: This is used by Sileo and recommended to be used just to maintain compatibility.

Example JSON from https://repo.nepeta.me/sileo-featured.json
```
{
  "class": "FeaturedBannersView", 
  "itemSize": "{296, 148}",
  "itemCornerRadius": 10,
  "banners": [
    {
      "url": "https://repo.nepeta.me/featured/relocate.png",
      "title": "Relocate",
      "package": "me.nepeta.relocate",
      "hideShadow": false
    },
    {
      "url": "https://repo.nepeta.me/featured/notifica.png",
      "title": "Notifica",
      "package": "me.nepeta.notifica",
      "hideShadow": false
    }
  ]
}
```

***

# Displaying Depictions
Zebra uses the Web depiction to display package information. When requesting the depictions, it sends 3 new headers.

# Accept-Language

Zebra sends the `Accept-Language:<Device Language>` when requesting the depiction URL. If you so wish, you can localize the depiction text using this information.

# Payment-Provider

Zebra also sends `Payment-Provider: API`, this can be used to determine that Zebra supports the modern payment API. If you would like to change the Depiction to hide redundant sale information, you can check for this.

# Dark Mode

When the user chooses the darkmode, Zebra will post the header `Dark:TRUE`. If you would like your repo to provide a darkmode with colors that match, Zebra uses White text with a darker background with the hex `#161616` and links being `#ff9400`

If the user has selected the oled darkmode in settings, Zebra will also post the header `Oled:TRUE`.

For static sites (For example Github Pages) Zebra changes its user agent by adding the word "Dark" for darkmode, "Oled" for Oled darkmode and "Light" for normal light mode.

# Link Tint Color

If you so choose, you can implement colors that match Zebra's button and link tint color. This color is posted by the http header `Tint-Color:<hex>`. As an example, Zebra may post the header `Tint-Color:#6680FA`.
