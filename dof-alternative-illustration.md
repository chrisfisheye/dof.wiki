
* Scenario description

Let's imagine I want to estimate the dof to infinity from the beginning of the puddle for this image

<img src="./alternative-1.jpg" alt="Alt text" width="600"/>

Let's say I do not know at which height above the ground it was shot, is there another way to estimate the f# required ? 

> [!NOTE]
> It was shot using  focal length = 20mm

# hyperfocal diameter

<img src="./estimate_height.jpg" alt="Alt text" width="600"/>
We can estimate the height of the man at the leff border of the image, 1.7 meter. He fills about 1/5 of the heoght so the vertical field of view at this position is 8.5 meters.
This means that the dof to infinity from his location is
> **f# = 400/8500 * 20 =  0.94**
<img src="./alternative-2.jpg" alt="Alt text" width="600"/>

# Estimate f# for the desired dof

We can estimlate any dof in the reference plane, here I am interested for the dof from the puddle to infinity.

<img src="./alternative-3.jpg" alt="Alt text" width="600"/>

So I have extended the dof and I will need approximatively f# = 2.5.

Of course, I will have to focus in the middle, where the green cross is located.

# Confirmation of estimated f#

Using the formula described in this document

$\Large f_\\# = f  \frac{k}{h}  r$

We will take k = 400 for the total dof (while 800 is from the focus point).

We will take r = 1/2 as a rough estimate (slightly lower in fact)

h = 1600, I consider that this is was shot at eye level, 1.6 meter

This gives f# = 2.5 !!

Both method give the same result !!

