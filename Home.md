# **Geogramint's Wiki**
<p align="center">
<img src="https://user-images.githubusercontent.com/52386954/180621099-fc352f54-391b-4cf2-8a75-f91417abf98b.png" width=400 />
</p>

1. <a href="#what">What Is Geogramint?</a>
1. <a href="#purpose">What Is Geogramint For?</a>
1. <a href="#how">How Does Geogramint Accomplish Its Goal?</a>

<a name="what" />

## What Is Geogramint?

Geogramint is an OSINT tool that uses Telegram's API to find nearby users and groups. Inspired by [Tejado's Telegram Nearby Map](https://github.com/tejado/telegram-nearby-map), which is no longer maintained, it aims to provide a more user-friendly alternative.

Tejado's Telegram Nearby Map received every 25 seconds all nearby users with [TDLib](https://core.telegram.org/tdlib) from Telegram and with three distances from three different points, it was possible to calculate the position of the nearby user. This is no longer possible, Telegram lowered the accuracy of the "People Nearby" function in february 2022.

Geogramint displays the approximate location of nearby users and groups according to Telegram. This means that you will only see results from `500m`, `1km`, `2km`, etc.

<a name="purpose" />

## What Is Geogramint For?

Geogramint can be used for open source intelligence (OSINT) investigations applied in conflict zones, dangerous areas, remote locations or sensitive facilities. According to Telegram, they have over 700 million monthly active users. Users and groups that enable Nearby can be detected by the tool. 

Nowadays Telegram is used by many [cybercriminals](https://web.archive.org/web/20220612220146/https://www.ft.com/content/cc3e3854-5f76-4422-a970-9010c3bc732b), [terrorists](https://futureuae.com/m/Mainpage/Item/3656/encryption-threats-how-telegram-turned-into-a-terrorist-platform), mercenaries and soldiers from different countries.

## How Does Geogramint Accomplish Its Goal?

Geogramint does this by:
* Takes coordinates from the OpenStreetMap interface.
* Makes an API call using [Telethon](https://github.com/LonamiWebs/Telethon) with the coordinates to get all nearby users and groups that have Proximity feature enabled.
* Download all users and groups profile pictures, if available.
* Displays the results and provides them in json format.

Geogramint does not use any kind of hacking or magic to get all this informations. 

## Articles where Geogramint is mentioned :

🇫🇷 https://projetfox.com/2022/08/geogramint-outil-osint-geolocalisation-telegram/

🇬🇧 https://projetfox.com/en/2022/08/geogramint-an-osint-geolocalization-tool-for-telegram/

🇫🇷 https://projetfox.com/2023/07/osint-presence-militaire-russe-en-bielorussie/

🇬🇧 https://projetfox.com/en/2023/07/osint-russian-military-presence-in-belarus/

🇬🇧 https://sector035.nl/articles/2022-34

🇬🇧 https://espysys.com/blog/geogramint/

🇪🇸​ https://derechodelared.com/geogramint-osint-telegram/

🇯🇵 https://blog.b-son.net/2022/09/week-in-osint-2022-34.html

🇬🇧 https://www.osintme.com/index.php/2022/10/18/the-osint-me-ultimate-guide-to-telegram-osint-and-privacy/

🇬🇧 https://medium.com/@ibederov_en/military-intelligence-using-osint-methods-4aae1df2d812

🇷🇺 https://www.gazeta.ru/tech/2023/02/14/16245883.shtml

🇷🇺 https://tomhunter.ru/press-center/blog/geolokacziya-ispolzuem-metody-osint.html

🇫🇷 https://www.xmco.fr/conferences-fr/retour-sur-la-journee-osint-du-fic-2023/
