### For v1.8.0 and above
Description will be here soon. (working on it)

### Until v1.7.1
The Desktop version of Game Dev Tycoon is powered by [node-webkit](https://github.com/rogerwang/node-webkit) which is a chromium-based web browser that allows offline html apps. Node-webkit ships with great debugging tools which you can leverage to develop and debug your mods.

To debug mods, you can enable a toolbar in Game Dev Tycoon by editing the `package.json` file which lives inside the root folder of the Game Dev Tycoon installation.

Just set the `toolbar` parameter that is visible inside the `package.json` to true.

When you start Game Dev Tycoon, you can see the node-webkit toolbar. Remember that you can also switch into windowed mode from the games settings menu which will make debugging easier.

In the toolbar, just click the 'stack' icon which then brings up the developer tools. Go to `Sources` and open the left side-bar and you will see all loaded JavaScript files.

Once you open a file you can set breakpoints and access all sorts of other debugging tools.

Alternatively you can use the remote debugging feature of node-webkit as described in [HOWTO Debug Game Dev Tycoon](http://forum.greenheartgames.com/t/howto-debug-game-dev-tycoon/8847)