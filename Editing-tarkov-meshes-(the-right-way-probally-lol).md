# You will need
https://github.com/AppeazeTheCheese/TarkovBundleHelper

https://unity3d.com/get-unity/download

https://github.com/SeriousCache/UABE
# The process
Step 1. Find a model, one thats not too big, one thats not too small, you'll wanna keep it within the 10 mb range, 

Step 2. Edit the model to better fit Tarkov. Make it have removeable pistol grip, or removeable FS/RS, Muzzle, etc

Step 3. Bring in your base weapon. For a pistol, use a pistol, revolver, use a revolver, for a rifle, use a rifle, etc. This will give you a basis on sizing within blender as the size in blender is the actual size in game, Make the sizes match up, make it alittle bigger if the weapon in real life is bigger, Overlap the original model with your new model. Like below
![](https://media.discordapp.net/attachments/907849143878311977/1045591004054552676/image.png?width=1246&height=701)
If you dont want to edit the animations, make sure it lines up at keypoints, like the pistol grip, magazine port, and charging handle.

Step 3.5. Set material name to ``m0mat``, This is Tarkov's mat name, you can do this in unity, but it has to be set to m0mat, 

Step 4. APPLY YOUR TRANSFORMATIONS with CTRL + A. Make sure position, scale, rotation are selected, press enter, then export as OBJ, I havent had success with FBX, or DAE, so i would advise using obj. 

Step 5. Open up unity ``2019.4.39F1`` for tarkov versions greater then 12.11.17. For lower versions, it will be ``2018.4.29F1``. IT MUST COORASPONDE WITH THE VERSION OF TARKOV, IT MUST BE EXACT OR ELSE YOU WILL CRASH, OR YOUR ITEM WILL BE DOGE. 

Step 6. This step is in two parts. Depending on what version of tarkov you are modding for.

Step 6, Unity 2019. Click on assets, import new asset, select your obj file, once it is in your file browser, click on it in the file browser, at the bottom, set ``Mesh Compression`` to ``Low``, on the left hand side, Click apply. drag into workspace. Set rotation to 0, and X-Y-Z pos to 0.

Step 6, Unity 2018. Import your obj, set rotations to 0, and set X-Y-Z pos to 0.


Step 7. Open the build menu, click add open scenes, then click build, 

Step 8. Open UABE, click open, locate your sharedassets0.assets and select your asset within UABE, click export dump, save it somewhere and remember where it saved, 

Step 9. Open the bundle with the meshes of your base item, eg, glock/client_assets.bundle and find the mesh you need to edit, copy the name of it, and then open the UABE dump file you created a few moments ago, change string m_Name's value to the name you just copied, and save it. 

Step 10. click import dump, and then save the bundle somewhere, 

Step 11. Open up Tarkov bundle helper. Go through and generate new CAB-ID's for your bundles, this will pervent any interfearance with vanilla files.

# Setting depentancys

In order for your model to work, after being loaded, you need to set the depends in UABE, The easiest way to do this, is to open the texture bundle, the weapon container/item container and the client_assets.bundle all at the same time in UABE. After that go into the container, and click on the cab id, then the depenancys tab, you will see something like this
![](https://media.discordapp.net/attachments/907849143878311977/1045588153026748436/image.png?width=1130&height=700)
 
In the ones that have a resolve, those are the ones you want to edit where it points, this would be to your new CAB-ID's for the bundles you edited, and then generated new CAB-ID's with Tarkov bundle helper. This would be in the format of NEWCABID/NEWCABID, So if my cab ID was nikitagae it would be nikitagae/nikitagae Once you change the CAB-ID in the text box, you then set the resolve to "None" and then save the bundles, And then there is your completed bundle. 

After all is said and done, you should end up with this, 
![](https://media.discordapp.net/attachments/907849143878311977/1045591902398980096/image.png?width=1246&height=701)

To test the bundle, drag it to the base bundle, and replace it, make sure to back it up, or you can use AKI's bundle function to replace it automatically on server start. Start the game, and look at the item, it should of changed, if you get doge, or its a hell spawn, you did something wrong, 

thats all folks