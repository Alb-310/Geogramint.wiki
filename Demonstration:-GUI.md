## Contents
1. <a href="#setup">Configure Geogramint</a>
    1. <a href="#api">Telegram's API</a>
    1. <a href="#account">Account settings</a>
1. <a href="#interface">Explanation of the interface</a>
1. <a href="#scan">Begin a scan</a>
1. <a href="#result">Explanation of the results</a>
    1. <a href="#interfaceR">On the interface</a>
    1. <a href="#file">In the files</a>
1. <a href="#report">PDF Reports</a>

<a name="setup" />

## Configure Geogramint

Once Geogramint is installed, you will need to configure a few things before you can start using it. You will need a Telegram account. If you don't have one, create one first and then come back to us.
<p align="center"> 
<img src="https://user-images.githubusercontent.com/52386954/181844565-89a8d74c-90e6-40a0-b230-3b47384a6af3.png">
</p>

<a name="api" />

### Telegram's API

To use Geogramint, you will need to obtain the API hash and API id linked to your account. Open [my.telegram.org](https://my.telegram.org/auth)

<p align="center"> 
<img src="https://user-images.githubusercontent.com/52386954/181844965-0d1d9576-4ca3-4dc5-b08e-555cbf44a9a4.png">
</p>

Log in using the phone number linked to your account, then go to `API development tools`. Once you configured your "App", you will have access to the `api_id` and `api_hash`.
![image](https://user-images.githubusercontent.com/52386954/212498045-ab6ea67c-ea62-4adb-ac7b-ac8a40504822.png)

<p align="center"> 
<img src="https://user-images.githubusercontent.com/52386954/181845373-0a817ac0-8f45-40d6-9852-c7b793b169f3.png" width=500> <img src="https://user-images.githubusercontent.com/52386954/181845853-f514ed67-964e-4bca-8001-3831a737d8c4.png" width=500>
</p>

Back to Geogramint, now go to `Settings` and fill in all the required information.

<p align="center"> 
<img src="https://user-images.githubusercontent.com/52386954/181846204-64e5cffb-a09b-421e-a440-e8a166a2be2e.png" width=800> <img src="https://user-images.githubusercontent.com/52386954/212498045-ab6ea67c-ea62-4adb-ac7b-ac8a40504822.png" width=500> <img src="https://user-images.githubusercontent.com/52386954/212498137-94df9e3c-9be6-4b85-9dfe-115f6f2bffe8.png" width=500>
</p>

Set the `Extended Report` option to your preference : if enabled, all detected entities will be displayed on the PDF reports, otherwise only detected entities up to 2000m radius.

<a name="account" />

### Account settings

In order to use Geogramint, you will need to put a profile picture on your Telegram account and change some privacy settings. With [Tejado's Telegram Nearby Map](https://github.com/tejado/telegram-nearby-map), we didn't have to make all of these changes, but Telegram has since made changes to its API. Perhaps they realized that some people who were practicing osint were using its Nearby feature for purposes other than its primary function.

After choosing a profile picture, go to `Settings`->`Privacy and Security` and enable `Profile Photo` to everybody.
<p align="center"> 
<img src="https://user-images.githubusercontent.com/52386954/181847397-5bec5ded-ea4f-4418-8fa0-b78150ae36aa.png" width=400>
</p>
Let's go back to Geogramint
<a name="interface" />

## Explanation of the interface

The interface of Geogramint is quite simple:

![screen](https://user-images.githubusercontent.com/52386954/181848122-d6ff8658-1a40-42e2-a35d-f0d3e825c830.png)

+ `Settings Button`: you should have already used it in the previous part, it is the button that allows you to access the settings menu to configure Geogramint.
+ `Search on map`: it's the search feature. You can move the map to a certain location by using it with coordinates in the `lat, lon` format. __Ex:__ `35.174655830253165, 33.36142587267438` for the city of Nicosia in Cyprus.
+ `Start scan of a zone`: By clicking, you launch a scan, on the pin point of the map, to search for users or groups nearby.
+ `Reset a search`: You will need to click on it if you want to run a new scan. Clicking it will delete all the profile pictures downloaded to `Geogramint/cache_telegram/users/` and `Geogramint/cache_telegram/groups/`. You also delete `Geogramint/cache_telegram/users.json` and `Geogramint/cache_telegram/groups.json`, the json results of your scan.

<a name="scan" />

## Begin a scan

We will start by using the search feature with the coordinates of Nicosia in Cyprus `35.174655830253165, 33.36142587267438`.
<p align="center"> 
<img src="https://user-images.githubusercontent.com/52386954/181852293-62395796-9dc9-4e75-a97b-45cd00fcdd66.png" width=600>
</p>

It's time to run a scan. 

Once the `Start Search` button is clicked, a pop up window will appear and ask for a code and a password (optional).
<p align="center"> 
<img src="https://user-images.githubusercontent.com/52386954/181856326-b4594166-5458-42c3-b35f-cfe4e9d3d3dd.png">
</p>
Enter the code you received from Telegram (either by sms, Telegram message or phone call) in the pop up.
If you have activated the two-step verification, write your password. 

Here are the results of the scan:
![results](https://user-images.githubusercontent.com/52386954/181853193-eb923702-66be-4a24-95b9-c363be1a9fbb.jpg)

<a name="result" />

## Explanation of the results

<a name="interfaceR" />

### On the interface

For all users in the area, Geogramint will display Profile picture, `Id`, `First Name`, `Last Name`, `Username` and `Distance`. Some of those information may not be available due to the privacy settings of the user.

<p align="center"> 
<img src="https://user-images.githubusercontent.com/52386954/181854294-a819fe12-f342-4be9-832d-2d67c0daeb40.png">
</p>

For groups in the area, Geogramint will display Profile picture, `Id`, `Name` and `Distance`. Some of those information may not be available due to the privacy settings of the group.
<p align="center"> 
<img src="https://user-images.githubusercontent.com/52386954/181854460-1ddceb10-d373-4119-b49f-0e3cfdc4b4fe.png">
</p>

The users and groups in green were located within a radius of `500m` around the point of origin. Those in yellow were located within a radius of `1km`, and those in orange within `2km` radius. Those in red, they were located within a radius of `3km` or more around the point of origin.
<p align="center"> 
<img src="https://user-images.githubusercontent.com/52386954/181854036-7cdb669f-ebaf-4873-870c-69a1db5db6b0.png"> <img src="https://user-images.githubusercontent.com/52386954/181854838-df00610a-286b-481c-a93b-5ef6ded56c36.png">
</p>

<a name="file" />

### In the files

Geogramint provides more details from a scan in `Geogramint/cache_telegram/`.

+ All detected users are available in `Geogramint/cache_telegram/users.json` and `Geogramint/cache_telegram/users.csv`, each user has his `id`, `First name`, `Last name`, `Phone number` and `distance` if available. For searches in countries with non-Latin alphabets, it is recommended to check the `json` or `csv` output in UTF-8 to get the correct spelling of the names.
+ All detected groups are available in `Geogramint/cache_telegram/groups.json` and `Geogramint/cache_telegram/groups.csv`, each group has his `id`, `name` and `distance` if available. For searches in countries with non-Latin alphabets, it is recommended to check the `json` or `csv` output in UTF-8 to get the correct spelling of the names.
+ All profile pictures of users and groups are available in `Geogramint/cache_telegram/users/` and `Geogramint/cache_telegram/groups/`. They are named by the `id` of their corresponding user or group.

<p align="center"> 
<img src="https://user-images.githubusercontent.com/52386954/212497918-83d2b8b6-f4c7-42bf-a810-9696e053e887.png">
</p>

<a name="report" />

## PDF Reports

Since v1.2, Geogramint allows to export the results as a pdf report :

![Annotation 2023-01-14 220220](https://user-images.githubusercontent.com/52386954/212497491-8976103f-9bb5-475a-95d7-7711959cef41.png)

By clicking the `Export PDF` button, a file selector will pop-up and allows you to choose the location and name of the pdf.

In the pdf report, you will find all the data acquired by Geogramint. Depending on your settings, users whose location is >3000m will be displayed or not.

<p align="center"> 
<img src="https://user-images.githubusercontent.com/52386954/212497851-608973e4-e731-49fc-9c2b-590be6916502.png">
</p>