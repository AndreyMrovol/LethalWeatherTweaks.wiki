# WeatherTweaks

"Simple" mod that adds a few tweaks to the weather system.

Currently, vanilla weather system is completely random - it means that weather condition can exists for few days in a row, which makes it _not very fun_ to play - this mod aims to fix that.

## Features

- More advanced weather picking system
- Fully synchronized weather between host and clients
- [Fully configurable weighted system](Configuration#weights)
- Weathers on a new save try to mimic default vanilla behavior, which didn't happen with any modded moons present
- [Uncertain weather mechanic: shown forecast won't always be 100% accurate](UncertainWeathers)
- (optional) [No certain weather conditions shown mode](Configuration#4-special-modes)
- (optional) [Always unknown weather mode](Configuration#4-special-modes)

## Conditions

Weather calculation operates based on weights defined [in the config file](Configuration#weights).

## Building

This project uses [LethalLevelLoader](https://github.com/IAmBatby/LethalLevelLoader), which needs to be imported manually into the project's `lib` directory.

## Support

If you encounter any issues or want to provide feedback, please hit me up [on Github](https://github.com/AndreyMrovol/LethalWeatherTweaks/issues/new) or on [Lethal Company Modding Discord](https://discord.com/channels/1168655651455639582/1203871322841808906) - I'll be happy to help.

## Credits

This project uses [LethalCompanyTemplate](https://github.com/LethalCompany/LethalCompanyTemplate), licensed under [MIT License](https://github.com/LethalCompany/LethalCompanyTemplate/blob/main/LICENSE).

This project uses [ConsoleTables](https://github.com/khalidabuhakmeh/ConsoleTables), licensed under [MIT License](https://github.com/khalidabuhakmeh/ConsoleTables/blob/main/LICENSE).

This project uses Xilophor's [LethalNetworkAPI](https://github.com/Xilophor/LethalNetworkAPI).

This project uses IAmBatby's [LethalLevelLoader](https://github.com/IAmBatby/LethalLevelLoader).

This project uses colored weather display inspired from [CorporateRestructure](https://thunderstore.io/c/lethal-company/p/Jamil/Corporate_Restructure/), using code from [SimpleWeatherDisplay](https://thunderstore.io/c/lethal-company/p/SylviBlossom/SimpleWeatherDisplay/) licensed under [MIT license](https://github.com/SylviBlossom/LC-SimpleWeatherDisplay/blob/main/LICENSE).

Inspiration for uncertain weather mechanic came from [UnreliableWeatherReports](https://thunderstore.io/c/lethal-company/p/MatthiewPurple/UnreliableWeatherReports/), [HiddenWeather](https://thunderstore.io/c/lethal-company/p/UnofficialJhonPlant/HiddenWeather/) and [UnknownWeather](https://thunderstore.io/c/lethal-company/p/Term/UnknownWeather/).

Massive thanks to Electric131, Easyidle123, anon, Clark and whole [TheMostLethalCompany discord](https://discord.gg/themostlethalcompany) for their [feedback, testing and support](https://discord.com/channels/1180619962751144050/1201565358318956665).
