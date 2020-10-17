![M doll walks](https://github.com/mdotstrange/MDoll/raw/main/_images/walk.png)

* I did some more testing of render output with Unity Recorder. I was surprised to find it can output Quicktime movies using the ProRes codec 0_0. That's much more convenient that image sequences so I'm going with 2048 x 854 at 24fps using ProRes 4444 codec.

* The file sizes aren't huge but my PC's hard drives are all more than half full and they are small SSD's at 512 gb. So I decided at some point in the next month I need to **EXPLODE THE BUDGET** and get a $199 2tb SSD drive to hold the shots from the film.

* I did some experiments using a Ragdoll to prevent character limb penetration, it works well. If you turn down the muscle control of the ragdoll it doesn't affect the animation at all but it does prevent hands from penetrating torso's and things like that. This allow me to work fast without having mesh penetration which always sucks.

* The manual way to fix mesh penetration from animations is to manually edit the animation which takes too long.

Ragdoll on the M doll
![M dolls ragdoll](https://github.com/mdotstrange/MDoll/raw/main/_images/ragdollCollision.png)

* I was using Unity's built IK for the HeadLookAt's from the last update. I switched over to using FinalIK's look at since I already own that and they are much nicer. Slate has a FinalIK addon package so I didn't even need to code my own actions.

* I did make a Slate action to control Puppetmaster ragdolls though and experimented with animated that in a scene

* I played around with changing gravity in a scene as well. I'm testing things so I know what options I have to be creative when I'm in production. You can test/try new things while in production but I prefer to stay modal and once I'm in production that's what I'm doing instead of experimenting.

* I also tested camera cuts in Slate. I've used them many times before but you should always retest everything before starting a big production. Don't assume anything works as it did.

* While testing the camera cuts I noticed the motion blur was interpreting the camera changes as motion and blurred out everything for a frame on a camera cut. I created a little script that disables then enables the motion blur on a cut. I did it a sort of wonky way and requested the Slate dev add a "OnCameraCut" callback- though it is open source so I could just make one myself.

Here is my test Slate cutscene with the different things I'm testing
![Slate screen cap](https://github.com/mdotstrange/MDoll/blob/main/_images/slater1.png)

* So I'll probably iterate on this test scene for a day or two more testing some core things before I move forward and start collecting/creating the assets I need to make the film.

* Here is an unlisted [Youtube video](https://www.youtube.com/watch?v=7chxOXXy7VM)  with my test clip I was working on today. 

* The unprofessional instinct at this time is to want to rush forward and start building sets and modeling/animating characters BUT this is just the prototype stage. This test cutscene is the prototype for the whole film so I need to test things and work out how I'm going to do things before moving forward.

Goodbye says M doll
![M doll waves](https://github.com/mdotstrange/MDoll/raw/main/_images/tester.png)

