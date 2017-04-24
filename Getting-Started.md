Have you already seen how to [Import library into Eclipse](Import-library-into-Eclipse)?
Let's see how to start using the Engine :)

## Create a window
Let's start creating an [Engine2D](Engine2D) object
```java
Engine2D engine = new Engine2D();
```
Now we need to create our window. To do that simply call the `createWindow` method
```java
engine.createWindow(900, 900 / 16 * 9, 1, "Test Window");
```
The `createWindow` method accepts 4 arguments, as you can see in the [Engine2D](Engine2D) wiki page.

The first one is the _width_ of the canvas. I'm setting it to 900px.

The second one is the _height_ of the canvas. By using the `width / 16 * 9` expression, I'm making sure that the canvas aspect ratio will be 16:9.

The third argument is the _scale_. What do I mean with scale? When you leave your scale to 1, the window will be created with the exact dimensions specified before for the canvas. However, if the scale is greater than 1, width and height will be multiplied by this value. The window will be greater than the canvas and so everything rendered on it will be scaled up.

The last argument is the _title_ of the window.

When you run the code a window will be opened. The grey background indicates that the Engine isn't running.



## Initialize the Engine
Now that we have our window it's time to start using the Engine.

The first thing we can do about it is to use
```java
engine.start();
```
to run the Engine. Running the program will now open a black window as proof of it.

Every second the [Engine](Engine) will log the FPS and the number of [Objects](PhysicsObject). You can disable that by setting to false `engine.logFPS` and `engine.logObjects`.

<br />

Now let's see how to tell our engine what to do every frame. We need to use the `update` method. This method accept as argument an [UpdateCallback](UpdateCallback) object. Let's see how to use that.

```java
engine.update(new UpdateCallback()
{
	@Override
	public void update()
	{
		//Code to execute
	}
});
```

In the next part of the "tutorial" we'll see how to create [Objects](PhysicsObject).

<br />

<table border="0"><tr><td width="1000px"><strong>Previous Guide: <a href="Import-library-into-Eclipse">Import library into Eclipse</a></strong></td><td width="1000px"><div align="right"><strong>Next Guide: <a href="Creating-Objects">Creating Objects</a></strong></div></tr></table>