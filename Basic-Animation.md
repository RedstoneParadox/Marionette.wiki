**Note: This tutorial assumes that you are already familiar with creating a new entity and entity renderer.**

## Setting up the Model

In this tutorial, we are going to be creating and animating a basic cube model. First, we will need to create a new model extending `ExtendedEntityModel`, which implements `AnimationPlayer`and will automatically step through animations.

```java
public class TutorialEntityModel extends ExtendedEntityModel<TestEntity> {

}
```

Now we just need something to rotate, so we'll create a new `ModelPart` in the constructor.

```java
	public final ModelPart part;

	public TestEntityModel() {
		part = new ModelPart(this);
		part.addCuboid(-8, -8, -8, 16, 16, 16);
		part.setPivot(0, 16, 0);

        }
```

This will create a cube for us to spin about its center.

## Animating the model

After creating the part, you need to create a new `Animation.Builder` and setup an animation track.

```java
	public final Animation spinAnimation;

	public TestEntityModel() {
		//...

		spinAnimation = new Animation.Builder()
				.startTrack(0.0f)
				.keyFrame((float) (2 * Math.PI), 100)
				.completeTrack((t -> part.yaw = t))
				.build(this, true);
        }
```

Calling `startTrack()` creates a new track which interpolates from a starting value, `0.0f` in this case over a series of key frames created by calling `keyFrame()`. Each key frame represents a control point on the time-value curve; when creating a track with four key frames for example, it will first interpolate between the first and second points, then the second and third points, and finally the third and fourth points. After this, we call `completeTrack()` and pass a `FloatConsumer` that will be used to take the interpolated values and use them to set the rotation about the y axis of the model part. Calling `build()` and passing the model itself as the `AnimationPlayer` and `true` to indicate that this animation should be repeating.

After this, we need to call `play()` on `spinAnimation` so that it runs as soon as the entity loads into the world.

```java
public class TestEntityModel extends ExtendedEntityModel<TestEntity> {
	public final ModelPart part;
	public final Animation spinAnimation;

	public TestEntityModel() {
                // Make sure to set the dimensions for your texture
		textureWidth = 16;
		textureHeight = 16;

		part = new ModelPart(this);
		part.addCuboid(-8, -8, -8, 16, 16, 16);
		part.setPivot(0, 16, 0);

		spinAnimation = new Animation.Builder()
				.startTrack(0.0f)
				.keyFrame((float) (2 * Math.PI), 100)
				.completeTrack((t -> part.yaw = t))
				.build(this, true);

		spinAnimation.play();
	}

	@Override
	public void render(MatrixStack matrices, VertexConsumer vertices, int light, int overlay, float red, float green, float blue, float alpha) {
		part.render(matrices, vertices, light, overlay, red, green, blue, alpha);
	}
}
