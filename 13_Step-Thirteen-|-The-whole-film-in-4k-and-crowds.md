* I was curious as to whether it would be practical to render the whole film itself in 4k, so I did some tests and Unity Recorder takes the same amount of time to render in 4k as it does in 2k due to GPU rendering magic 0_0 So the film will be in 2.39:1 at 4096 x 1716

* The video file sizes are much larger but big hard drives are cheap so thats not a problem. That 37 second clip is about 3.7gb in size.

* Here's a [4k test clip](https://www.youtube.com/watch?v=_GMseKpiFXI)

* I went back and re-rendered the films opening sequence in 4k. Every sequence is a Unity scene so re-rendering them is as easy as opening the scene and pressing record on Unity Recorder. To prevent any issues with prefabs I'm saving out new Prefab variants for each actor in each sequence if they need any changes too them. Prefab conflicts/unwanted changes across scenes could be a problem if I'm not careful.

* If anyone is reading this at the current time which I doubt- you can check the issues to see that I'm almost finished with the storyboards. After that I'll start production.

* I've been storyboarding some scenes that require crowds in and around the scenes so I created a simple little crowd sim system for the film. You can see a [test clip of it here.](https://www.youtube.com/watch?v=9z_g4Z3DWMw).

* The crowd sim has a simple state machine that consists of [Do nothing] - [Look at position] - [Walk to position] - [Play random animation].

* It will randomly move between these states. For movement I'm using the Navmesh system. To prevent actors from bunching up too much I added a little code so that if an actor is %60 or more to its destination it fires a raycast in its forward direction. If it hits another actors joints I set a new destination a sort distance using its -transform.forward. I sync that with an animation so it looks like they jump back. Long explanation short, it looks like they bump into the back of an actor and jump backwards.

* The LookAt and WalkTo positions are chosen at random from a list in the "CrowdBoss" class that populates each "CrowdBoy" on scene start. The CrowdBoy's get new random positions each time the state machine resets which is after every successful action. 

* All the actors have ragdolls that use Puppetmaster so you get all these random physics collisions. I can also have the main actors walk through a crowd and since all the actors also have Ragdoll/Puppetmaster setups they will interact with the crowd physically. I can't even imagine trying to animate all this stuff by hand. To be a powerful independent filmmaker from now and to the future you need to know how to code.

* Way back when I remember reading about how the tool called Massive was used to do crowd sims in some big films. I remember how complex and impenetrable it seemed before I gained experience in game development and programming. Now creating a crowd sim is one of the simpler things you can do in game dev when you have a powerful tools like Unity and C#. I only spent about 30 minutes on my simple solution, if you spend a few days or a week you could make something really powerful. I only built it out as much as I need for the film.

* I should be finished with the storyboards in a day or three and then production will ramp up again.