If you are just getting started with ZestKit have a look at the included demo scenes. They demonstrate all the most commonly used tweens. The sections below will pinpoint the most common tweens and show how to customize the tweens to fit your needs.


#### Extension Methods

Several extension methods are available to cover the most common tweens. These are by far the easiest way to get started with ZestKit. They basically hide all the internals of the library and let you focus on just tweening. All of the configuration methods in ZestKit are chain-able letting you utilize the autocomplete feature of your IDE to guide you through the available options. Lets start with the most basic and common example: a position tween. The example will then add some configuration options one-by-one so that you can get a feel for how setting up a tween works.

```csharp
// tweens a Transform from it's current position to Vector3.one over the course of 0.5 seconds
transform.ZKpositionTo( Vector3.one, 0.5f ).start();
```


```csharp
// this variant adds a 2 second delay to the position tween
transform.ZKpositionTo( Vector3.one, 0.5f )
	.setDelay( 2f )
	.start();
```


```csharp
// now we are customizing the ease type for the tween. The EaseType enum has several to choose from.
// also of note is that you can use an AnimationCurve as well instead of an EaseType for even greater
// control over the tween.
transform.ZKpositionTo( Vector3.one, 0.5f )
	.setDelay( 2f )
	.setEaseType( EaseType.BounceIn )
	.start();
```


```csharp
// we have added 2 ping-pong (back and forth) loops
transform.ZKpositionTo( Vector3.one, 0.5f )
	.setDelay( 2f )
	.setEaseType( EaseType.BounceIn )
	.setLoops( LoopType.PingPong, 2 )
	.start();
```

```csharp
// finally, we will override the position that we begin the tween via the setFrom method
transform.ZKpositionTo( Vector3.one, 0.5f )
	.setDelay( 2f )
	.setEaseType( EaseType.BounceIn )
	.setLoops( LoopType.PingPong, 2 )
	.setFrom( Vector3.zero )
	.start();
```

Hopefully, by this point you have a cursory understanding of how the chaining configuration system works. Just use the autocomplete suggestions to see whats available to you or have a look at the interfaces in the ITween.cs file.

We should know how to setup a tween at this point. The extension methods make that super easy. In reality, they are just taking care of some minor housekeeping for us. The way ZestKit is setup provides some nice flexibility and if you want to get into tinkering with its internals there are only a few objects you should know about.

- ```ZestKit```: the only MonoBehaviour subclass present. It is very simple class with a simple mind. All it nows about is calling a tweens ```tick``` method. When the tween is done (tick will return true indicating completion) it removes the tween from it's internal List. That is all it does.

- ```Tween<T>```: the state holder. The ```Tween``` class manages the tween's state (running, paused, complete). It knows how to count from 0 to the duration of the tween. It doesn't, however, know which object or property it is tweening. It only cares about the type of the tween (int, float, Vector2, etc).

- ```ITweenTarget<T>```: the simplest of all the ZestKit players. All it does is set the tweened value.

- ```AbstractTweenTarget<U,T>```: this is a handy base class that implements ITweenTarget<T>. If you use this as a base class when creating a new ITweenTarget all you have to do is right-click -> Refactor -> Implement abstract members and the IDE will essentially write the class for you. See the TweenTargets.cs file for a bunch of examples.

- ```Zest```: this is a special little helper. It can be used with or without ZestKit (very handy for making quick coroutine tweens in just a few lines of code for example). It consists of a series of methods that handle the tween math including easing.

- ```AbstractTweenable```: tweens that aren't even tweens. More info is available in [this wiki page](https://github.com/prime31/ZestKit/wiki/AbstractTweenable:-Taking-Tweening-to-Another-Place-Altogether)
 

This class/interface structure lets us separate out the responsibilities. All of the tweenable types are already written and ready for use (```Tween<T>``` subclasses). Anytime you need to tween something new the only thing required is to make a new ```TweenTarget<T>``` which consists of just a single method to set the final tweened value.

Now lets have a look at what is happening under the hood in one of the extension methods. We'll look at the ZKalphaTo method. The comments below break down what is going on.

```csharp
// the MaterialAlphaTarget class implements ITweenTarget<float>. All it needs to know how to do is
// set the value on the object being tweened (in this case, a Material color property)
var tweenTarget = new MaterialAlphaTarget( self, propertyName );

// alpha is a float so we are going to need the built in FloatTween to handle the tweening. There are
// built in *Tween classes for all tweenable values. We also set the initial state of the tween
// and pass along the tweenTarget so it knows where to send the tweened value
var tween = new FloatTween( tweenTarget, self.GetColor( propertyName ).a, to, duration );
```


## Completion Handlers

Sometimes you need to know when a tween completes or when a loop iteration finishes. You can use the set*CompletionHandler methods to set an Action that will be called at the appropriate time. The example below will run the tween and when it is complete the completion handler will be called which is a method in the current class (someMethodToCallWhenTheTweenCompletes).

```csharp
quad.ZKpositionTo( Vector3.one, 0.3f )
	.setCompletionHandler( someMethodToCallWhenTheTweenCompletes )
	.start();
```


For most folks that will work just fine and you can stop reading. This next section is for folks who want to avoid all possible allocations at the expense of slightly more verbose code.

Without going into the details of how .NET/Mono works with regard to closures let's just say that when you pass a delegate that is a named method in your class (as in the example above) you will get an allocation. The same would be true if you just called that method in an anonymous delegate like this: ```() => this.someMethodToCallWhenTheTweenCompletes()```. With ZestKit, we can optimize away this allocation. The way ZestKit does this is by providing a context property that you can set to whatever you want. Below is a modified version that will not cause any allocations for the completion handler:

```csharp
quad.ZKpositionTo( Vector3.one, 0.3f )
	.setContext( this ) // notice that we are setting the context here which will be available in the tween
	.setCompletionHandler( tween =>
	{
		var self = (OurClass)tween.context; // here we can fetch and cast our context without allocating
		self.someMethodToCallWhenTheTweenCompletes();
	} )
	.start();
```

ZestKit has built in tweens for all of the most commonly tweened properties. Sometimes you may want to tween a property that is custom to your class or that ZestKit doesn't have a built in tween for. You have a few options to do this. Let's go over the pros and cons of each.

- **PropertyTweens class**: this is the easiest way to go.
  - Upsides: the PropertyTweens class can tween any property straight away and it does it really fast
  - Downsides: under the hood, it uses reflection so it does allocate a bit of memory (but only at creation time. Each tick after that does not reflect). Not a big deal on desktop but on mobile avoiding allocations is key.

- **Implement ITweenTarget**: add one method to your class and you can make it a tween target ready for use.
  - Upsides: doesn't allocate like the previously mentioned PropertyTweens, easy to implement, great for custom properties in custom classes
  - Downsides: none really

- **Subclass AbstractTweenTarget**: create a tiny subclass of AbstractTweenTarget and you have a reusable tween target for your next project
  - Upsides: this is how ZestKit handles it's tween targets internally, easy to implement, great for tweening Unity objects due to it's reusability
  - Downsides: allocates a tiny class (it just has a single pointer) so if you need several hundred thousand for whatever reason you may want to cache the class instances if you are on mobile

Let's have a look at examples of each of these so that we can best determine which to use and so that we have a roadmap for creating our own tween targets.


### PropertyTweens Class

PropertyTweens can tween any int, float, Vector2/3/4, Quaternion or Color/32 property anywhere. Take a look at the 2 examples below. The first one tweens the Unity LensFlare color property and the second tweens a custom class property.

```csharp
PropertyTweens.colorPropertyTo( lensFlare, "color", lensFlare.color, Color.blue, 0.5f )
	.start();
```


```csharp
public class MyClass
{
    public Vector2 myVector { get; set; }
}

PropertyTweens.vector2PropertyTo( myClassInstance, "myVector", myClassInstance.myVector, Vector2.one, 0.5f )
	.start();
```


### Implement ITweenTarget

We will extend the MyClass example above to illustrate how we can implement ITweenTarget to make it tweenable. All we have to do is implement the interface's single method:


```csharp
public class MyClass : ITweenTarget<Vector2>
{
    public Vector2 myVector { get; set; }

    public void setTweenedValue( Vector2 value )
    {
        myVector = value;
    }
}
```


### Subclass AbstractTweenTarget

As previously mentioned, this is how ZestKit handles it's tween targets internally. This method is usually the best choice if you are working with any Unity objects. It produces the kind of code that you can add to your own reusable library or even send a pull request if its for a fairly commonly tweened item.

AbstractTweenTarget makes adding new tween targets super easy by letting the IDE do the work for us. Just right-click -> Refactor -> Implement abstract members. When subclassing AbstractTweenTarget there are two generic types: the first is the type of object being tweened and the second is the value type being tweened (ScrollRect and Vector2 in the example below). Stick in an optional constructor to set the _target at object creation time and you're all done (the _target can also be set via AbstractTweenTargets.setTarget method when the tween is actually being created).


```csharp
public class ScrollRectTarget : AbstractTweenTarget<ScrollRect,Vector2>
{
	public override void setTweenedValue( Vector2 value )
	{
		_target.normalizedPosition = value;
	}

	public ScrollRectTarget( ScrollRect scrollRect )
	{
		_target = scrollRect;
	}
}
```


ZestKit borrows the GoKit spline system for animating along a spline. It includes a handy visual editor and it can handle straight line, cubic bezier, quadratic bezier and catmull rom splines. The visual editor lets you save out a .asset file with the spline details so that it can be loaded up when needed. Lets check out a couple examples:

```csharp
// we first need some points to move through
var points = new Vector3[] { new Vector3( 0, 0, 0 ), new Vector3( 5, 5, 0 ), new Vector3( 0, 0, 0 ), new Vector3( -10, 0, 0 ) };
// create a new Spline with the points and optionally close the path
var spline = new Spline( points );
spline.closePath();

// setup the tween just like we would any other tween and set it running
var splineTween = new SplineTween( transform, spline, 5f );
splineTween.setDelay( 0.5f )
	.setEaseType( EaseType.CubicInOut )
	.start();
```


Taking the same example above but loading the spline from one created with the visual editor:

```csharp
// create a new Spline with an asset stored in the StreamingAssets folder
var spline = new Spline( "demoRoute" );
spline.closePath();

// setup the tween just like we would any other tween and set it running
var splineTween = new SplineTween( transform, spline, 5f );
splineTween.setDelay( 0.5f )
	.setEaseType( EaseType.CubicInOut )
	.start();
```


#### Visual Path Editor

Speaking of the visual path editor, you can access it by creating an empty GameObject and adding the DummySpline script to it. The script is named in such a way that it will remind you do delete it when done editing your paths (hopefully). It is not required at runtime at all. The script is only needed when editing paths in the editor. The visual path editor lets you create, load and save paths right in the Unity editor.

ZestKit has a few different types of splines available that are automatically selected for you. If you have 2 points in your path obviously only a straight line is possible. If you have 3 points a quadratic bezier is used. If you have 4 points a cubic bezier is used and if you have more than 4 points a Catmull-Rom or full Bezier spline is used (you can choose when creating the Spline via the useBezierIfPossible parameter). The visual editor will automatically adjust itself depending on which spline type is used. If you want to use a straight line path even though you have more than 4 nodes you can do so by using the alternate constructor for the Spline class passing true as the third parameter.

By default, all TransformVector3Tweens are cached. These are far and away the most commonly used tweens so there is no good reason not to cache them. Caching for other tween types can be configured in the ZestKit class. There are several ZestKit.cache* bool fields that you can just flip to true and caching will occur automatically. One thing to note is that caching occurs only when you use the ZK extension methods. If you are manually creating your tweens it is up to you to pull from the cache. Fetching an item from the cache is done via the following (using FloatTween as an example): ```var tween = QuickCache<FloatTween>.pop()```


### Reusing Tweens

ZestKit lets you reuse any tweens that you create in addition to caching. You can call the ```setRecycleTween``` method to tell ZestKit if you want to mark the tween for reuse or not. If you do so, ZestKit will not recycle the tween when it is complete. It will remove it from it's internal list and you can reuse it later by calling ```prepareForReuse``` before starting it again. Here is an example to illustrate reusing a tween:


```csharp
var t = transform.ZKpositionTo( Vector3.one )
	.setRecycleTween( false );

// start it up
t.start();

// some time later
t.prepareForReuse( transform.position, Vector3.zero )
	.start();

// even later, this time after the tween is done we dont need it anymore so we tell ZestKit to recycle it
t.prepareForReuse( transform.position, Vector3.one )
	.setRecycleTween( true )
	.start();
```



### Nobody Knows Your Game Better Than You!

ZestKit has a ton of flexibility baked in but when it comes down to it you know your game best. If you are going to be doing a huge amount of tweens it is recommended to enable caching for the tween types that you will be using heavily. In addition, you can warm the caches to avoid creating any objects at runtime.

Lets look at an example. If your game will be doing a ton of Vector2 and Color tweens you can easily prepare for the load. We did some profiling and we know that there will often be 15 simultaneous tweens of each type going on. Just call the following code sometime before you start tweening. You can of course adjust the types that are cached but we will stick to Vector2 and Color for this example.

```csharp
ZestKit.cacheVector2Tweens = true;
ZestKit.cacheColorTweens = true;
QuickCache<Vector2Tween>.warmCache( 15 );
QuickCache<ColorTween>.warmCache( 15 );
```


### QuickCache is There For You

As an added benefit, you can use QuickCache to cache any objects at all. It is not limited to ZestKit classes. That being said, it is a tiny class that is limited in scope so don't go trying to stick ParticleSystems in there! It requires that the class being cached has a parameterless constructor. The API is simple so feel free to use it to cache anything at all. Example usage with a custom class is below.

```csharp
public class MyClass
{
	// some properties and stuff

	// the required parameterless constructor
	public MyClass()
	{}
}

// warm the cache
QuickCache<MyClass>.warmCache( 3 );

// fetch an item from the cache (creating a new one if necessary)
var item = QuickCache<MyClass>.pop();

// all done with item so stick it back in the cache
QuickCache<MyClass>.push( item );
```

