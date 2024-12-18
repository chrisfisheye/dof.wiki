
## Scenario description

Sometimes we may not know/estimate the height over the ground. Or maybe after the photo was taken, we do not remember at what height it was taken

Let's imagine I want to estimate the dof to infinity from the beginning of the puddle for this image

<img src="./alternative-1.jpg" alt="Alt text" width="600"/>


## estimate method

The interesting point is that we may estimate the height over the ground by **estimating any height in the scene between the reference plane and the horizon line**
I have shown in green the different possible estimates, they are all equivalent, just take the one you think you can estimate the most accurately.

<img src="./estimate_height.jpg" alt="Alt text" width="600"/>

Because this corresponds in fact to the camera height over the plane, then we simply use the usual formula for calculating the f#:

$\Large f_\\# = f  \frac{k}{h}  r$

We will take k = 400 for the total dof (while 800 is from the focus point).

We will take r = 1/2 as a rough estimate (slightly lower in fact)

h = 1600, I consider that this is was shot at eye level, 1.6 meter

This gives f# = 2.5

> [!NOTE]
> There may be a tilt to take into account but in most cases
> this tilt is neglectible
