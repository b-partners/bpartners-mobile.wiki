To make a release on google play, considering you already have a binary to upload.
( If you don't have yet, here is the link on how to build it on a specific environment: [How to build a binary ](https://github.com/b-partners/bpartners-mobile/wiki/WI-:-How-to-build-the-app-on-a-specific-environment) )

**Note that the deployed version must be a **higher version** than the previous one.**

Requirements:
> * You must have access to the google play console account, you can get it from aws ssm:

```sh
Link to [google play console]( https://play.google.com/console/u/1/accept-terms)
/bpartners/dev/google-play/email
/bpartners/dev/google-play/password
``` 

> * You must have the .aab file

> * Click on the project Bpartners

Now that you are on the google play console dashboard of our Bpartners project:
> * Click on the left side bar menu `Production`

![image](https://user-images.githubusercontent.com/99045924/212844076-acbce4f4-e68d-496c-93b4-8963652599f7.png)

> * Click on edit release on the top at the right

![image](https://user-images.githubusercontent.com/99045924/212844182-0dec2ade-aff8-4336-9e77-7704f2ed053d.png)

> * Drop the bundle

![image](https://user-images.githubusercontent.com/99045924/212844281-4bdebf4a-3055-4fc9-a62a-a8f652996097.png)

> * Then, review release

After that, you have to wait for the version to be released :) 



