## Contents
1. <a href="#setup">Configure Geogramint</a>
    1. <a href="#api">Telegram's API</a>
    1. <a href="#account">Account's settings</a>
1. <a href="#interface">Explanation of the interface</a>
1. <a href="#scan">Begin a scan</a>
1. <a href="#result">Explanation of the results</a>
    1. <a href="#interfaceR">On the interface</a>
    1. <a href="#file">In the files</a>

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
<p align="center"> 
<img src="https://user-images.githubusercontent.com/52386954/181845373-0a817ac0-8f45-40d6-9852-c7b793b169f3.png" width=500> <img src="https://user-images.githubusercontent.com/52386954/181845853-f514ed67-964e-4bca-8001-3831a737d8c4.png" width=500>
</p>

Back to Geogramint, now go to `Settings` and fill in all the required information.

<p align="center"> 
<img src="https://user-images.githubusercontent.com/52386954/181846204-64e5cffb-a09b-421e-a440-e8a166a2be2e.png" width=800> <img src="https://user-images.githubusercontent.com/52386954/181846317-b5b0ce35-70f3-40da-8cef-eb9c61d37d90.png" width=500> <img src="https://user-images.githubusercontent.com/52386954/181846458-18fdaf1c-7585-494d-a79c-a248bcfac6ec.png" width=500>
</p>

<a name="account" />

### Account's settings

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

+ All detected users are available in `Geogramint/cache_telegram/users.json`, each user has his `id`, `First name`, `Last name`, `Phone number` and `distance` if available. For searches in countries with non-Latin alphabets, it is recommended to check the `json` output to get the correct spelling of the names.
+ All detected groups are available in `Geogramint/cache_telegram/groups.json`, each group has his `id`, `name` and `distance` if available. For searches in countries with non-Latin alphabets, it is recommended to check the `json` output to get the correct spelling of the names.
+ All profile pictures of users and groups are available in `Geogramint/cache_telegram/users/` and `Geogramint/cache_telegram/groups/`. They are named by the `id` of their corresponding user or group.

<p align="center"> 
<img src="https://user-images.githubusercontent.com/52386954/181855661-84d2f955-578a-4ae4-a974-71f86830efbf.png">
</p>

