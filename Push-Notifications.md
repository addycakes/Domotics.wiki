To setup Apple Push Notifications Service (APNS) between the raspberry pi and an iOS device you need to first configure an Xcode project for push notifications and install a service on the pi to send notifications.  

I followed [Ray Wenderlich's excellent guide](http://www.raywenderlich.com/32960/apple-push-notification-services-in-ios-6-tutorial-part-1) on configuring an app for APNS and used this [python library by djacobs](https://github.com/djacobs/PyAPNs) to send notifications.

One tip for once the app is all setup for remote notifications, place this line
<pre>
    [[UIApplication sharedApplication] registerForRemoteNotifications];
</pre>
in the didFinishLaunchingWithOptions method of AppDelegate.m will call didRegisterForRemoteNotificationsWithDeviceToken and allow you to get your device token

<pre>
 UIUserNotificationSettings* notificationSettings = [UIUserNotificationSettings settingsForTypes:UIUserNotificationTypeAlert | UIUserNotificationTypeBadge | UIUserNotificationTypeSound categories:nil];
    [[UIApplication sharedApplication] registerUserNotificationSettings:notificationSettings];
</pre>

For PyAPNS, you need the cert and key .pem files to be separate, so you can skip those steps of Ray's guide.  Once you have the .pem files created and the app setup, all that is left is to put the .pem files on the raspberry pi and write a script to test it out.

The trick I found to making it work without any user interaction is to not use a password during the creation of the .pem key file, or remove it after the fact if you already entered one.

[Here is a program](https://github.com/addycakes/Domotics/BreakIn.py) I used to send a notification when a door is opened when nobody is home.