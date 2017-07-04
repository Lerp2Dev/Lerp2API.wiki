With this system you can save and load tags, layers, axis and buttons in a quick and easy way.

#### Which is the difference between an axis and a button?

A button only has a KeyCode to be controlled. A axis is a little bit more complex, adding sensibility, an inverse button and the possibility of invert its movement.

## To save everything:

### Tags & Layers:

Create files dedicated to the Layers & Tags. In the place you want. Later, the API will search for them.

The name in every case, for the Layers is: RequiredLayers.txt (If you order them, you will obtain an "orderer" result, there is still no way to control the order between files)
						for the Tags is:   RequiredTags.txt

### Axis & Buttons:

To save them is a little bit different, because by default, the Input Manager of can't be edited in runtime.

By this reason, the thing we have to do is use the Custom Input Manager that is inside of your API (there we have the manual: https://github.com/daemon3000/InputManager/wiki).

Is easy to use, but it doesn't have the same way to operate of the Tags & Layers, because the data from Axis & Buttons is a little bit more complex and can't be stored a simple text, it is serialized as JSON.

To introduce a value in this tool, we only have to call to LerpedInputs.AddAxis (if we want to add an axis) or to LerpedInputs.AddButton (if we want to add a button). Then, we need to pass a new instance of type AxisData or ButtonData, respectively. This basically, will contain data/info from the Axis/Button. The rest will be done by the API, for example, the loading and saving of files.

**Suggestions:** Use those methods in a continous and organized way in the desired scripts of your Asset, the only fact that you have to pay attention, is that to load and save this information you have to use the methods Awake/OnEnable or Start from your MonoBehaviour. 

As we show you below:

![Object in the scene that will contain the script](https://i.gyazo.com/e589395ae05e7193c76cb7cdefe26aab.png)

![Script created](https://i.gyazo.com/efa6ea990a25cb92ec564c1572502ba5.png)

![Object with the script attached](https://i.gyazo.com/3d43ed6eb0b62a6d590e77cccbfc6a2b.png)

![Script with code](https://i.gyazo.com/89e0443d65f1c0502859993de31eb017.png)

## To load everything:

As we have said before, this is easy, the only thing that you have to create are files with the Tags & Layers (as much as you need or want) or code for the Axis & Buttons. The API will do the rest, searching for them, getting its Tags & Layers and putting them in the Editor of Unity.

**Important fact:** The maximum number of Layers that Unity let you create is 24. You should not abuse of them.

**More suggestions:** We suggest to use this once we will export our Project as a new package for the Asset Store (at least, Tags & Layers), to assure that the next user will use this won't have problems.