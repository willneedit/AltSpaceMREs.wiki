# GLTF-Loader

**A.K.A. I've got that nifty object I want to put on display, how can I put it up without too much hassle?**

## Setup

It's easy. Let's say you have an object residing at https://willneedit.github.io/MRE/misc/Drider_Baking.glb (yup, that's the monster I've put on display in my homespace), you'd need to create an MRE and use the following URL to configure it.

`ws://willneedit-mre.herokuapp.com/app?name=gltf&gltf=https://willneedit.github.io/MRE/misc/Drider_Baking.glb`

*Protip:* Use the 2D mode to put it down. Easier to deal with typos that way.

## Cool, is there more to it?

If you have an *animated* model using bone/armature animation, it *might* be possible to put it on display as well. Add `&animate` (or `&animate=animationName` if your animation has a distinct name) to the end of the URL, and it should work.

### Troubleshooting

1. *Doesn't show anything at all*: Errors regarding the loading of the objects are completely disregarded by now. They're already working on it. But if you see nothing, it's most probably because there's an error in the object's URL you provided or the hosting server is down.
1. *Animation doesn't play*: Animations are still a bit iffy. As far as I've seen, only bone animations work. Trying to animate something using position/rotation/scale or using morphing targets for vertex animations simply fail work. Same as with the animation names. If the model provides no name, the animation is addressed as 'animation:0' as far as I've seen.