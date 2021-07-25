<a name="_top" />
# Purpose
This repository is trying to answer the question. How do I get custom `MonoBehaviour`s out of Unity and into Valheim? 

# How to use custom MonoBehaviours that have come with your assets. [&uarr;](#_top "Top")

If you have purchased assets from the asset store more-than-likely you have gotten a small handful of custom .cs scripts that control certain aspects of your asset. When you try to use those prefabs with Valheim you are usually met with a sea of yellow text explaining how it cannot locate script portions. In the example today we will be working with particle systems respectively therefore the focus of this wiki will be around that style of deployment. 

## First Steps [&uarr;](#_top "Top")

1. Download your custom asset in Unity for my example I will be using one of my paid assets [Kripto MeshFX](https://assetstore.unity.com/packages/vfx/particles/spells/mesh-effects-67803)
1. Next head to your Project Settings in Unity we need to make sure we have a few things in the "Player" setup properly 
1. ![Unity Project Settings](https://github.com/VMP-Valheim/CustomMonoScripts/blob/main/How%20To%20Package%20MonoRepo.dll/UnityProjSettings.png)
1. The next thing you need to do is setup your prefab to use your custom `MonoBehaviour` component and bundle it.
1. After you have your object created with this custom `MonoBehaviour` component attached. You need to compile the `MonoBehaviour` into a usable format by your mod / Valheim . You need to click the Assets drop-down tab. Then select
Open C# project. This will open up a visual studio project related to your Unity project. 
![Open C#](https://docs.microsoft.com/en-us/visualstudio/gamedev/unity/media/vs/vstu-open-csharp-project.png)

## Visual Studio [&uarr;](#_top "Top")

Visual Studio should have opened automatically based on the last step. There COULD be some work to do here depending on how your scripts are written but there is a high chance you won't need to do much. Just press CTRL+B to build the project that has opened when finishing step 4 in the prior sequence. ![Visual Studio project view](VSProjectview.png)

This will build all the ***.dll** files for your unity project. You will require one of these files in order to use your custom `MonoBehaviour`s with your mod. 

Now you have built the **Assembly-Csharp.dll** that you require to make these custom `MonoBehaviour`s work with your mod. 

you can locate this file in `UnityProjectFolder\Library\Scriptable Objects\Assembly-CSharp.dll`

this shows the **dll** location in my project that is called Valheim

![Locationofdllfile](dlllocation.png)


## Logic Flow [&uarr;](#_top "Top")

```mermaid
sequenceDiagram
Unity ->> Visual Studio: Compile Project into DLL's
Visual Studio -->> Mod Project: Move into Mod Project for reference by prefabs
```


## Usage in your mod [&uarr;](#_top "Top")

When you want to deploy this **repository.dll** of custom `MonoBehaviour`s in your mod so you can have your cool prefabs do something with this mod. 

You will need to do just a few items in the project for your mod. 

First you need to add your **Assembly-CSharp.dll** created earlier to your mod project as a file to be embedded
![Scripts Location in unity example](embeddedasset.png)

Once you have done that you will need to use a little code to stream this file on Awake() in order for the prefabs to be able to have their scripts find the supporting functions once they load into ObjectDB/Znet

```c#
public void Awake()
{
  Stream stream = Assembly.GetExecutingAssembly().GetManifestResourceStream("DefaultProjectNamespaceGoesHere.Assembly-CSharp.dll");
  byte[] buffer = new byte[stream.Length];
  stream.Read(buffer, 0, buffer.Length);
  Assembly assembly = Assembly.Load(buffer);
}
```

Witness your scripts working in game :D 

![Proof of working concept](POC.PNG)
