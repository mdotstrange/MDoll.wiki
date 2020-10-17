![M doll image](https://github.com/mdotstrange/MDoll/raw/main/_images/Dude4.jpg)

* I did some more testing with the two Unity assets I'm considering using for stop motion styled characters(Clayxels and Mudbun)
* I was able to get some decent results with both of them but more testing of the animation process is required to make a decision
* I began testing output options for Unity. These are tools that output the image sequences of the film.
* Since I'm using the Cutscene tool Slate I first started with its Render component. It worked well enough but capped frame rate at 60 fps. The file will be rendered at 24pfs.  I also want to render as high as 120fps as well so I can get some "overcranked" footage to use for slow motion stuff.
* Unity's Recorder allowed me to use any fps and worked well so I'm going with that for now.

* I set up a simple test scene to test this stuff
![test scene view](https://github.com/mdotstrange/MDoll/raw/main/_images/Scenview.png)

* I first tested to see if I could get smooth 24 fps and 120 fps output- that went well.
* I then tested animating the focal distance to control dof blur- its clunky but it works. I might create a script to smooth it out a bit.
* Something I hate doing when I'm doing sound design/effects for films is adding footfalls- its so tedious!
* When making games I use animation events to do things on a frame accurate basis like playing footstep sounds. I tested to see if animation event fired sounds work when playing as a Slate cutscene- it worked.
* I'm not sure if I'll try and script some stuff so I can at least use these footsteps for the main actor or just use them as a reference- needs more testing.
* Then I tested animation blending and the look at actions in Slate- this also worked well
* Check this Unlisted [Youtube video](https://www.youtube.com/watch?v=3bR-MWbmkaE) to see some video from these tests
