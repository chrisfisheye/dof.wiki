
# Some interesting properties

Let's summarise some of the interesting properties:
* The dof in the plane of reference has **constant length WHEREVER the focus point is located**
* the dof extends linearly with f#

> [!IMPORTANT]
> This means that if we can estimate any dof (not necessarily the one we want to calculate) with any method, then we have the flexibility to place this dof anywhere in the focal plane and extend/reduce if needed.

# The hyperfocal diameter method

Instead of estimating the height of the camera above the reference plane, we will simply estimate the size of **ANY** object in the object plane. The method uses this formula:
* D = Ra with
    * D: horizontal field of view at the focus plane
    * a : aperture diameter.

We can write 
> **f# = R/D * f**

This method has been described by Tom Axford, member at dpreview in [this thread](https://www.dpreview.com/forums/post/59870188)

We can apply it at the near limit of the dof and adjust R. 

In fact for an horizontal field of view calculated at the near limit we can use R = 600. For a vertical field of view we use R = 400.

# Adjust the dof

You can then place the dof anywhere you want in the reference plane and adjusts its length with the f#.

