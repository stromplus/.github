<p align="center">
  <img src="assets/icon.svg" alt="" width="96">
</p>

<h1 align="center">Strøm+</h1>

<p align="center">
  <strong>Open-source Danish electricity prices, for iPhone, Android and the web.</strong><br>
  See when power is cheapest, what one kWh really costs, and what your own use costs.
</p>

<p align="center">
  <a href="https://stromplus.dk">stromplus.dk</a> ·
  <a href="https://github.com/stromplus/.github/blob/main/CONTRIBUTING.md">Contribute</a> ·
  <a href="https://github.com/stromplus/.github/blob/main/SECURITY.md">Security</a>
</p>

<br>

<table align="center">
  <tr>
    <th width="33%">iPhone</th>
    <th width="33%">Android</th>
    <th width="33%">Web</th>
  </tr>
  <tr>
    <td align="center"><a href="https://github.com/stromplus/strom-plus"><img src="assets/ios.jpg" alt="Strøm+ on iPhone" width="220"></a></td>
    <td align="center"><a href="https://github.com/stromplus/strom-plus-android"><img src="assets/android.jpg" alt="Strøm+ on Android" width="220"></a></td>
    <td align="center"><a href="https://github.com/stromplus/strom-plus-web"><img src="assets/web.jpg" alt="StrømPlus in the browser" width="220"></a></td>
  </tr>
  <tr>
    <td align="center"><a href="https://github.com/stromplus/strom-plus"><b>strom-plus</b></a><br>SwiftUI · widgets · Home Assistant and evcc</td>
    <td align="center"><a href="https://github.com/stromplus/strom-plus-android"><b>strom-plus-android</b></a><br>Kotlin · Jetpack Compose · Glance widget</td>
    <td align="center"><a href="https://github.com/stromplus/strom-plus-web"><b>strom-plus-web</b></a><br>React · Vite · no install needed</td>
  </tr>
</table>

## What it does

- **Price clock:** the next 24 hours at a glance, every 15 minutes, with the cheapest time marked.
- **Your real price:** spot price plus your grid company's tariff, Energinet, electricity tax, VAT and your supplier's add-on.
- **Your usage:** your own meter data from Eloverblik, coloured by what each hour cost.
- **Plan and save:** when to run the dishwasher or charge the car (apps), and a guide to reading your bill (web).

No account, no ads, no tracking. Your data stays on your device.

## How it fits together

<p align="center">
  <img src="assets/project.svg" alt="Energinet and Eloverblik feed the same price formula in the iPhone, Android and web apps" width="820">
</p>

Every app reads the same public data from [Energinet](https://www.energidataservice.dk/) and, if you connect it, your own usage from [Eloverblik](https://eloverblik.dk/). The apps share no code but use the same price formula and are tested against the same numbers.

## Get involved

- Found a bug or a wrong price? Open an issue in the app's repository.
- Want to help? Look for issues labelled `good first issue`, and read the [contributing guide](https://github.com/stromplus/.github/blob/main/CONTRIBUTING.md).
- All code is [MIT licensed](https://opensource.org/license/mit). The Strøm+ name and logo are not.
