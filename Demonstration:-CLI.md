## Contents
1. <a href="#setup">Configure Geogramint</a>
    1. <a href="#api">Telegram's API</a>
    1. <a href="#account">Account settings</a>
1. <a href="#commands">Explanation of all commands</a>
1. <a href="#scan">Begin a scan</a>
1. <a href="#result">Explanation of the results</a>
    1. <a href="#interfaceR">On the interface</a>
    1. <a href="#file">In the files</a>
1. <a href="#report">PDF Reports</a>

<a name="setup" />

## Configure Geogramint

Once Geogramint is installed, you will need to configure a few things before you can start using it. You will need a Telegram account. If you don't have one, create one first and then come back to us.

<p align="center"> 
<img src="https://user-images.githubusercontent.com/52386954/212498395-fef660a1-71d9-41c9-9f4f-fd778eb5f4a5.png">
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

Back to Geogramint, now use the command `set-config` to fill all required informations.

<p align="center"> 
<img src="https://user-images.githubusercontent.com/52386954/212498537-5ca4398d-826f-4e75-91f8-570d381a245f.png" width=800> <img src="https://user-images.githubusercontent.com/52386954/212498728-cb0b9a54-9c27-4d55-b82f-dcde1233fa00.png" width=800>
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
<a name="commands" />

## Explanation of all commands

There is not many commands in Geogramint, everything is simple:

![image](https://user-images.githubusercontent.com/52386954/212498816-ab8d086b-f2b5-4741-ba26-20167595532a.png)


+ `set-config`: you should have already used it in the previous part, it is the button that allows you to set the configuration of Geogramint.
+ `set-hash`: allows you to modify the api_hash in your settings.
+ `set-id`: allows you to modify the api_id in your settings.
+ `set-phone`: allows you to modify the phone number in your settings.
+ `set-report-settings`: allows you to modify your report preference.
+ `start-scan`: it's the scan feature. ⚠️  **To enter a negative latitude or longitude you must enclose the number in quotation marks and a space: `" -40.21312"`**

![image](https://user-images.githubusercontent.com/52386954/212498931-9f74e2b6-857e-45d8-a9d0-90ab82bf377c.png)

+ `reset-scan`: executing this command will delete all the profile pictures downloaded to `Geogramint/cache_telegram/users/` and `Geogramint/cache_telegram/groups/`.

<a name="scan" />

## Begin a scan

We will start by running a scan with the coordinates of Nicosia in Cyprus `35.174655830253165, 33.36142587267438`.

<p align="center"> 
<img src="https://user-images.githubusercontent.com/52386954/212499365-c88427cf-c021-4cf3-8df2-feac96a8efb0.png" width=600>
</p>

If it's your first try, Geogramint will ask you for the phone number linked to your account and then your confirmation code.

<p align="center"> 
<img src="https://user-images.githubusercontent.com/52386954/212499505-7749aa91-b8a7-45b0-bd6e-892475f90377.png" width=500> <img src="https://user-images.githubusercontent.com/52386954/212499587-ea6a50fe-0df6-458d-ad23-82f837bca704.png" width=500>
</p>



<a name="result" />

## Explanation of the results

<a name="interfaceR" />

### On the interface

For all users in the area, Geogramint will display in your terminal `Id`, `First Name`, `Last Name`, `Username`, `phone number` and `Distance`. Some of those information may not be available due to the privacy settings of the user.


<p align="center"> 
<img src="https://user-images.githubusercontent.com/52386954/212499705-c5643c8d-a4ed-4d97-8ef4-bb3e6c1363bc.png">
</p>

For groups in the area, Geogramint will display in your terminal the `Id`, `Name` and `Distance`. Some of those information may not be available due to the privacy settings of the group.

<p align="center"> 
<img src="https://user-images.githubusercontent.com/52386954/212499737-b895a4a6-a4ba-447e-9fe9-d393a05c64cc.png">
</p>

The users and groups in green were located within a radius of `500m` around the point of origin. Those in yellow were located within a radius of `1km`, and those in orange within `2km` radius. Those in red, they were located within a radius of `3km` or more around the point of origin.
<p align="center"> 
<img src="https://user-images.githubusercontent.com/52386954/181854036-7cdb669f-ebaf-4873-870c-69a1db5db6b0.png"> <img src="https://user-images.githubusercontent.com/52386954/181854838-df00610a-286b-481c-a93b-5ef6ded56c36.png">
</p>

<a name="file" />

### In the files

Geogramint provides more details from a scan in `Geogramint/cache_telegram/` (or in another place) depending on the options used with the `start-scan` command.

+ All detected users are available in `Geogramint/cache_telegram/users.json` and `Geogramint/cache_telegram/users.csv`, each user has his `id`, `First name`, `Last name`, `Phone number` and `distance` if available. For searches in countries with non-Latin alphabets, it is recommended to check the `json` or `csv` output in UTF-8 to get the correct spelling of the names.
+ All detected groups are available in `Geogramint/cache_telegram/groups.json` and `Geogramint/cache_telegram/groups.csv`, each group has his `id`, `name` and `distance` if available. For searches in countries with non-Latin alphabets, it is recommended to check the `json` or `csv` output in UTF-8 to get the correct spelling of the names.
+ All profile pictures of users and groups are available in `Geogramint/cache_telegram/users/` and `Geogramint/cache_telegram/groups/`. They are named by the `id` of their corresponding user or group.

<p align="center"> 
<img src="https://user-images.githubusercontent.com/52386954/212497918-83d2b8b6-f4c7-42bf-a810-9696e053e887.png">
</p>

<a name="report" />

## PDF Reports

Since v1.2, Geogramint allows to export the results as a pdf report : 

<p align="center"> 
<img src="https://user-images.githubusercontent.com/52386954/212497851-608973e4-e731-49fc-9c2b-590be6916502.png">
</p>

By using the option `--output-pdf`, you will export the results in a pdf report format. In the pdf report, you will find all the data acquired by Geogramint. Depending on your settings, users whose location is >3000m will be displayed or not.