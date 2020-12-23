* ![](https://github.com/mdotstrange/MDoll/raw/main/_images/FatsTrapped001.00_04_27_23.Still008.png)

* I haven't been updating the making stuff as much now because I'm actually making the film. I know people have been accustomed to "creators" making detailed making of videos themself etc BUT their work is short and/or mediocre. M doll is neither so I will focus on making the actual film instead of joining the "like and fav" crowd that I hate. I'm not trying to be peoples fake friend that monetizes their attention I'm making a movie over here ^_^

* After starting real production I've learned a lot about my workflow, what worked, what didn't.

* I ditched the detailed shot by shot controls I had added to Slate because it made things overly complex and I didn't end up adjusting much per shot besides DOF stuff, bloom and streak so I left those and removed the rest.

* ![](https://github.com/mdotstrange/MDoll/raw/main/_images/readjustedSlatye.png)

* This is where over preparing kills you- you start adding in all these details you don't even know you need yet and it clutters/slows things down. Creating sets/doing test renders is NOT the same as production so don't create tools etc based on doing tests. Wait until you get into production then add things as you need them.

* What made more sense is to create a Post Processing profile for each set piece then tweak the few settings that need to change on a shot by shot basis.

* ![](https://github.com/mdotstrange/MDoll/raw/main/_images/PPTemp.png)

* Above are some master scenes and post profiles. I ended up creating master scenes then I saved out several scenes based on the master for specific shots and/or groups of shots. On my PC cutscenes start to lag when they get around 40 seconds long so I break them up to keep things snappier.

* ![](https://github.com/mdotstrange/MDoll/blob/main/_images/SavedScenes.png)

* Above is some saved scenes and fbx and anim files. I found it is faster and easier to just import new animation files as I need them instead of importing tons of them and then having to sort through them when I need them. I have a browser tab with Mixamo on it, I load in the character I'm using and tweak/download animations as I need them. I also bought a lot of specialty asset packs but most all of them are for combat.

* I'm also using Ik components from Final IK to adapt the premade animations for how I want to use them. For example I need one actor to drag the dead body of another. I put the dead one into a Puppetmaster/Ragoll "dead" state and attached its hand to the other actors hand using FullBodyIK and a constraint. The actor doing the dragging also has an IK system on them- they are doing a walk animation but their arm/hand is constained to the ragdolls hand which makes it look like they are walking and dragging a dead body and you get all the cool physics extra stuff for free.

* ![](https://github.com/mdotstrange/MDoll/blob/main/_images/SceneView.png)

* Above shows how I organize my scenes in Unity. I found that when LIGHTS and FX are active the scenes really lag so I disable them when working and made it so the God class enables them when the scene is played.

* ![](https://github.com/mdotstrange/MDoll/raw/main/_images/God1.png)

* Other notes on using Unity to make an animated feature vs. professional 3d animation programs....

* There's less frame by frame tweaking, well almost none and instead I'm adjusting scripts and running simulations. For example I'm using IK and Ragdoll systems for various shots/actions, so I'll tweak some things then run the scene check/tweak/re-run. Its almost impossible to get EXACTLY what you want in this way but I'm treating it like a live action shoot and in a live action shoot its all about making compromises- its not as autistic/OCD as animation production is.

* There are some weird little visual artifacts like volumetric lights popping on and off here and there, nothing too obvious. If I have time I'll try and go back and fix them but I'm confident in the film as a whole and those little things don't bother me. If those things "ruin" it for viewers they are miserable people, too autistic/OCD to enjoy anything not "perfect", or haters- I don't care what any of those groups think so the show rolls on.

* Since "render" time is not an issue when using a game engine that time issue gets replaced with viewport performance. If your system is not beastly enough to handle your scenes its going to be a miserable time. When moving around scenes lags it really kills it. Unfortunately now (Dec 2020) is a really bad time to try and buy a high end GPU, everything has been purchased by bots/scalpers and is all sold out.

* If you are planning on creating a real-time filmmaking rig get the beefiest GPU you can buy as it is going to be the main limiting factor for your productivity and regulator of your sanity. A few times I found myself thinking "if only I could just do this in Cinema 4d" then I think about render times/compositing/Exr sequences etc and I snap back to being happy about real-time filmmaking. So you want the fastest GPU you can get and the CPU with the best single core performance you can get.