1. I did install reshade previously and using PSO2 tweaker to enable it's features. How do I uninstall it so I can use Gshade instead?

- You can simply follow the steps from [this page](https://arks-layer.com/reshade.php) and then afterwards proceed to installing Gshade by going through the [installation page here](https://github.com/hitman66/Gshade-PSO2-presets/wiki/Installation).


***


2. I'm a NA user and now having problems on initializing the program since it didn't start when the game loads up.

- Locate your `pso2_bin` folder, delete `d3d9.dll` ( 32-bit ) and rename `d3d11.dll` ( 64-bit ) to `d3d9.dll` or you can grab the `d3d11.dll` from the zip version of gshade and replace your d3d9 with it

***

3. I'm not interested on having blooms or DOF since I'm using those presets for gameplay instead. Is there any way to overcome the problem?

- You can untick ADOF for cinematicDOF to remove it or you can simply use `skybane[gameplay].ini` and stick to that.


***

4. Starting from Gshade 3.0, I started to notice the weird glitch on skins, is there any way to disable them?

- Disable everything by ticking this part of the menu.

![Disable texture modification](https://raw.githubusercontent.com/hitman66/Gshade-PSO2-presets/master/images/disable%20texture.PNG)

- Restart the game and everything should be fine afterwards


***

5. I had an issue regarding having error `0x76f73d63` when opening pso2 with reshade/gshade enabled. How do I get over this?

- Go to `pso2.exe` file which located in `pso2_bin` folder. Right click at that file and then select properties.
- Click `compatibility` tab and make sure you untick `Disable fullscreen optimizations` from there.

***
