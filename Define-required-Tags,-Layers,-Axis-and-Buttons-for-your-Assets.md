With this system you can save and load tags, layers, axis and buttons in a quick and easy way.

#### Which is the difference between an axis and a button?

A button only has a KeyCode to be controlled. A axis is a little bit more complex, adding sensibility, an inverse button and the possibility of invert its movement.

### Axis & Buttons:

We don't need to use the default Input Manager anymore, is enough by using the Custom Input manager. But first we need to take some first steps.

We can skip this steps, but I will explain this from scratch.

We need to set Serialization Mode to Force Text:

![The place were we change Serialization Mode](https://i.gyazo.com/fba9a61919708692ac0cbca9b7c21083.png)

##### This step is automatically done by the script, but you can still do it manually.

![Changing the mode](https://i.gyazo.com/309e63936ad7e144897ac4f9fbc3c971.png)

![Converting the old Input from Unity (backup)](https://i.gyazo.com/2d8a7b4c7a0ff805503d9d7a6c87a35b.png)

![Selecting the right file](https://i.gyazo.com/72a54ec066435ed765ba1f971ded8f7e.png)

![Setting the backup file](https://i.gyazo.com/63dead89f57ad112e9afd56933d2974d.png)

If everything goes right, you will see this:

![Alert](https://i.gyazo.com/547613097c8319fc98b6934626c053ea.png)

Now, we have to add the new Input Manager:

![Creating the new Input](https://i.gyazo.com/f89ed313a84d33643383b89ed4a4e2d1.png)

Once clicked it will create a new GameObject, and you can fill it as show below:

![](https://i.gyazo.com/38cffaa3ce49310bae3a741fe484bd3c.png)

### Tags & Layers:

## To save:

Now, the API has a clever system to manage them. When you declare it they are automatically saved (when a recompile happens). So, you don't have to worry about them.

## To load:

As we have said before, this is easy, the only thing that you have to create Tags & Layers in the Editor (as much as you need or want). The API will do the rest, saving automatically in a JSON, and later loading them after every play.

**Important fact:** The maximum number of Layers that Unity let you create is 24. You should not abuse of them.

**More suggestions:** We suggest to use this once we will export our Project as a new package for the Asset Store (at least, Tags & Layers), to assure that the next user will use this won't have problems.