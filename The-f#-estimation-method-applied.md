Let's take this example

<img src="https://github.com/chrisfisheye/dof/assets/156583869/164db7d0-8169-4d07-9f13-511869637460" width="800">


We use as the ground as the straight plane, the horizontal line show the position of the different distant planes. These planes are vertical.

In red is the focus plane. I can focus anywhere in the focus plane, here for instance I can focus on the red cross.

In blue the far dof limit we want to have behind the focus plane. Please note that the far limit is behind the house.

The part between these 2 horizontal lines represent about 1/4 of the total height of the image.

I can use 
> f# > focal_length/4

In my case I had used  focal_length = 23.3mm, this means I should use f#=6 at minimum. And that's it !!

Here are the assumptions:
* I am standing up on the ground, the altitude of the camera is about 1,6m (1600mm) above the ground.
* I want about 1600 pixels resolution in the height dimension of the image
* The camera is not tilted down/up too much relatively to the plane. Please note can often be neglected, otherwise there is a slight adjutement to make. 

For this picture I had used f#=9


