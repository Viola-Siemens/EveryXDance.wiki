# Introduction

Thanks a lot for choosing our EveryXDance mod to develop dependents or code-level linkage. Let me introduce how it works can what API you can use to create animations or preparation pose for mobs.

First, remember to add spongepowered mixin to your build.gradle:

```java
buildscript {
    repositories {
        maven { name="sponge"; url 'https://repo.spongepowered.org/repository/maven-public/' }
    }
    dependencies {
        ...
        classpath 'org.spongepowered:mixingradle:0.7-SNAPSHOT'
    }
}

apply plugin: 'org.spongepowered.mixin'
```

```java
dependencies {
    annotationProcessor 'org.spongepowered:mixin:0.8.5:processor'
}
```

***

# Create Animations

## BlockBench is recommended

If you are puzzled about choosing a software, I think [BlockBench](https://www.blockbench.net/) is one of the best choices for animators to create animations.

First, create a "Minecraft Skin", and choose "Zombie" model. It is recommended to use Minecraft default zombie entity texture, which makes it easier to create animations. You can also use Skeleton, Illager or any other models.

<img src="https://github.com/Viola-Siemens/EveryXDance/assets/31766783/9042e00c-248a-40e7-aaac-f1f4d4637479" style="floating:left"/>
<img src="https://github.com/Viola-Siemens/EveryXDance/assets/31766783/2a97b346-2f6b-4fd6-b344-18e626368b2e" style="floating:left"/>

Then, convert the project into modded entity.

![image](https://github.com/Viola-Siemens/EveryXDance/assets/31766783/8b96a6da-ef87-49dd-8755-98c6bce3a428)

Next, switch to animate mod, create a new animation. Now design your mob's dancing animation, feel free to make it! Notice that it is recommend to make 1-second, 2-second, 4-second and 8-second animations.

![image](https://github.com/Viola-Siemens/EveryXDance/assets/31766783/ea22a4f6-1642-4d91-9f98-54237ddbf4a0)

After making an animation, export it to a .java file.

![image](https://github.com/Viola-Siemens/EveryXDance/assets/31766783/ef00a183-626b-4724-992c-288b6028ecc7)

Open the file you exported, you may see the following code. Although it is not the final code for adding dancing animations, it is very close to your success!

![image](https://github.com/Viola-Siemens/EveryXDance/assets/31766783/1cbf1e1c-fe57-42ed-bf50-92f07de60a2f)

## How to transform the code

First, replace all `AnimationDefinition` with `DanceAnimation`, remove the `.looping()` because every dancing animations must be looping.

Second, all string-type identifiers for model part should be replaced with the corresponding `DanceAnimation.DancePart`. For example, `"Head"` -> `DanceAnimation.DancePart.HEAD`, `"Body"` -> `DanceAnimation.DancePart.BODY`.

Third, replace all `new Keyframe(...)` to `new DanceAnimationChannel.KeyframeHolder(...)`, and replace all `new AnimationChannel(AnimationChannel.Targets.ROTATION, ...)` with `DanceAnimationChannel.rotation(...)`, `new AnimationChannel(AnimationChannel.Targets.POSITION, ...)` with `DanceAnimationChannel.position(...)`, `new AnimationChannel(AnimationChannel.Targets.SCALE, ...)` with `DanceAnimationChannel.scale(...)`. Use `new Vector3f(...)` directly instead of `KeyframeAnimations.degreeVec(...)` or `KeyframeAnimations.posVec(...)` or `KeyframeAnimations.scaleVec(...)`. The backend will convert them automatically so you don't need to worry about that.

Finally, add first parameter of `DanceAnimationChannel.rotation(...)`, `DanceAnimationChannel.position(...)` or `DanceAnimationChannel.scale(...)` function. The parameter refers to the length (in second) of a certain animation channel, and the parameter of `withLength()` should be divisible by all lengths of each channel - because each channel will loop from the beginning to the end in any loop of the entire animation.

After the steps given above, you will get the correct code to add your own animation. If I don't make it clear, see [some presets given by the us](https://github.com/Viola-Siemens/EveryXDance/blob/dev/Forge-1.20.1/src/main/java/com/hexagram2021/everyxdance/client/animation/EveryXDanceAnimationPresets.java). If you still have trouble, please create a new issue to this repository and tell us what's puzzling you.

## Register the animation

[com.hexagram2021.everyxdance.api.client](https://github.com/Viola-Siemens/EveryXDance/tree/dev/Forge-1.20.1/src/main/java/com/hexagram2021/everyxdance/api/client) package stores all API classes for you to call. To register your animation, please subscribe `CollectDancePresetEvent` event from a **mod-bus** (NOT forge-bus) client event subscriber, call event#register to register your own animation preset.

# Create Preparation Pose for Dancing

There are three preparation pose for dancing provided by us - `HUMANOID_STAND` for standing like zombies and skeletons, `HUMANOID_SIT` for sitting like them on vehicles, and `HUMANOID_CRAWL` for crawling like pigs, cats and wolves. You can also create your own pose by following steps:

First, call `IDanceableModel.Preset.Preparation#create` to create your own pose.

Second, subscribe `CustomPrepareDanceEvent` event from a **forge-bus** (NOT mod-bus) client event subscriber. You can use something like `if(event.getModel() instanceof XxxModel xxxModel)` to check what kind of model is preparing to dance. Notice that CustomPrepareDanceEvent is fired each tick during an entity's dance, so please do not use replicated and inefficient computing code to handle the event - store the intermediate variables if needed.

# Make your mob danceable

Each mob who extends `Mob` also implements `IDanceableEntity`, so every mob is danceable. To enable their dancing, see [Enable Dancing](https://github.com/Viola-Siemens/EveryXDance/wiki/For-Players#enable-dancing).

Most entity models implement `IDanceableModel`. If you still can't make custom mob dance, make your model `implements IDanceableModel`. You can use optional mixin to make EveryXDance optional dependency instead of required dependency of your mod.