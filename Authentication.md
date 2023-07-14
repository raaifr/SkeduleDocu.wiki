# Email and Password

This is the default mode of authentication after registration. Users who already have a registered account can directly login using the email address and the password they provided. 
  
<img src="https://github.com/raaifr/SkeduleDocu/assets/76399197/d65919e9-0886-4754-a454-ef8d561662ff" width="350">
 
By default, password is hidden. Users can view the password they typed in by clicking the eye [ <img src="https://github.com/raaifr/SkeduleDocu/assets/76399197/af5375e7-6e38-432d-9954-7db240d1b9fa" width="16"> ] icon on the right side of the password field to reveal the typed in password in plain text.
 
<img src="https://github.com/raaifr/SkeduleDocu/assets/76399197/0c2864dd-3b5a-4273-8f59-e3dcc3a2aa5c" width="350">
 
If the credentials the user entered are incorrect the appropriate error will be displayed and authentication will fail until the proper correct matching credentials are provided.
  
<img src="https://github.com/raaifr/SkeduleDocu/assets/76399197/7992b8b6-daf2-470e-a8bc-96469070a538" width="350">
  


# Biometric Authentication

Biometric authentication is easy and fast to use. Users will not have to remember or type in password or PINs. Instead just have to scan your biometric feature, such as your finger or face, and you can access your app. This makes it more difficult for unauthorized users to access your app or data.

When enabled, this will be the default mode of authentication in every subsequent application launch. This option is available only if the user has logged in using email and password at least once. By default, biometrics authentication is disabled and users can enable it in settings after initial login. Make sure your device is setup properly to qualify for biometrics authentication. How to Setup my Device for Biometrics?

<img src="https://github.com/raaifr/SkeduleDocu/assets/76399197/8396c793-d362-4cda-977f-1f3a487a6e90" width="350">

&nbsp;<br>
&nbsp;<br>
> <picture>
>   <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Mqxx/GitHub-Markdown/main/blockquotes/badge/light-theme/note.svg">
>   <img alt="Note" src="https://raw.githubusercontent.com/Mqxx/GitHub-Markdown/main/blockquotes/badge/dark-theme/note.svg">
> </picture><br>
>
> We do not store or access your biometrics data stored in the device. Biometrics authentication is mediated by your device and not our application. We just simply request the device to authenticate via the preferred biometrics method and the device will inform the application whether or not the presented biometrics matches with the ones stored in the biometrics module of the device.
&nbsp;<br>

# FAQ

### First time login shows me a loading page and it just keeps loading. Nothing happens.
 
<img src="https://github.com/raaifr/SkeduleDocu/assets/76399197/c0f66334-4ea7-452c-8097-ca04ba0a2ae2" width="160">
 
This is a known Bug we are working on. Simply close the application, clear it from the recent app list and restart the application. This will resolve this issue.


### I Have enabled Biometrics authentication, but it says Authentication failed when application starts.
  
<img src="https://github.com/raaifr/SkeduleDocu/assets/76399197/0d7d0822-0059-4d44-9f5f-abe50fddfa52" width="160">

This is due to the device not being setup properly for biometrics authentication. The following needs to be setup for biometrics authentication to work properly on the device.
1. Have a Screen Lock Setup (PIN, Pattern or Password)
2. Have a Fingerprint Recorded on your device.

