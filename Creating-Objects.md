Now that we have [created our window and started our engine](Getting-Started) we can try to create and use [PhysicsObjects](PhysicsObject).
```java
PhysicsObject obj = new PhysicsObject(x, y, objectRender, material)
```
The PhysicsObject constructor takes in four parameters. 

The first two are the coordinates of our object on the canvas.

The third is an [ObjectRender](ObjectRender) object. Because ObjectRender is abstract, we can use an [ObjectTexture](ObjectTexture) or a [Shape](Shape) like a [Circle](Circle) or a [Rectangle](Rectangle).

The last argument is a [Material](Material) object.


So first we need to create an [ObjectRender](ObjectRender) (in my case a [Circle](Circle), specifying its radius) and a [Material](Material), specifying a density (for now keep that to 1).

Because I want my circle to have a stroke of 1 pixel, I also set that using `strokeWeight`.

```java
Circle c = new Circle(20);
c.strokeWeight(1);
Material material = new Material(1);
```

Now I can finally create my [PhysicsObject](PhysicsObject).

```java
PhysicsObject obj = new PhysicsObject(450, 100, c, material);
```

Because the object is automatically added to the scene, when we will run the code below we will see a ball falling down.

```java
Engine2D engine = new Engine2D();
engine.createWindow(900, 900 / 16 * 9, 1, "Hello");

engine.update(new UpdateCallback()
{
	@Override
	public void update()
	{
	}
});

Circle c = new Circle(20);
c.strokeWeight(1);
Material material = new Material(1);
PhysicsObject obj = new PhysicsObject(450, 100, c, material);

engine.start();
```

Actually what we see is a white ring falling down, bacause every [Shape](Shape) has the default stroke color set to white and the default fill color set to black. We can change that by using

```java
c.fill(Color.green);
c.stroke(Color.yellow);
```

Now let's create a lot of objects falling down. Because putting the code below directly into the [UpdateCallback](UpdateCallback) would be too exaggerated, I'll add

```java
if(r.nextInt(100) > 5) return;
```
to the top, where r is set before using
```java
Random r = new Random();
```

If we run the code now we will see circles randomly created falling down. Pretty boring, isn't it? Let's add a random force to our objects!

```java
obj.applyForce(Vector2D.randomVector(100));
```

Where 100 is the maximum length of the randomly created [Vector2D](Vector2D).

You can play with this value as well as with the density of the [Material](Material) to have the balls moving differently on the screen.

The final code:

```java
Engine2D engine = new Engine2D();
engine.createWindow(900, 900 / 16 * 9, 1, "Hello");
		
Random r = new Random();

engine.update(new UpdateCallback()
{
	@Override
	public void update()
	{
		if(r.nextInt(100) > 5) return;
		Circle c = new Circle(20);
		c.fill(Color.green);
		c.stroke(Color.yellow);
		c.strokeWeight(1);
		Material material = new Material(1);
		PhysicsObject obj = new PhysicsObject(450, 100, c, material);
		obj.applyForce(Vector2D.randomVector(100));
	}
});

engine.start();
```