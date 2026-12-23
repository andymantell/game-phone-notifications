# Phone notifications

A small page that signs a phone up to messages from my own PC, using web push.

Open https://andymantell.github.io/game-phone-notifications/ in Chrome on Android, install it, open it from the home screen and tap **Turn on**. It gives a sign-up text to put on the PC.

It has to be installed as its own app: when any other app from the same github.io address is installed, Chrome on Android 13 and later refuses notifications to pages no installed app covers, without asking.

Nothing here is secret. The key in `index.html` is the public half, which can check messages but not send them.
