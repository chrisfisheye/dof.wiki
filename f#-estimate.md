
Here is the diagram that you can find [here](Linearity-focus-blur)

![70f626d56295488c93e883494ff9a5f8](https://github.com/chrisfisheye/dof/assets/156583869/97c65074-08de-4f6f-8b83-383e3dcaddab)

* Equation 1: 

Here we note d and not d<sub>s</sub> the distance measured on the sensor.

$\Large s = \frac{a}{h} d$

Things get even more interesting.

In the sensor plane the equation above is valid but now with:  
* s the size of the blur (on the sensor)
* d the distance (on the sensor too).
* a = f/n where n is the f#

We want the size blur to be inferior to a max.

$\Large \frac{f}{n} \times \frac{d_{max}}{h} < s_{max}$  

$\Large n > \frac{f \times d_{max}}{h \times s_{max}}$

We can express smax relatively to the height L of the sensor with a number k
$\Large s_{max} = \frac{L}{k}$ 

For instance k = 800 gives acceptable resolution. This corresponds to circle of confusion commonly used = 0.03mm. **The results will be 100% consitent with a basic dof calculator with k=800**  
In portrait mode, you should use k = 1200.

and let's express d in term of a ratio r of the sensor Height

$\Large dmax = r \times L$

This gives the relation:

$\Large n > f  \frac{k}{h}  r$

# Application

Let's say you stand up directly on the ground so in average the camera will be at height 1600mm so k/h = 1/2 (we will express distances in mm). This is a very common case.

Image you want a proportion 1/3 sky , 2/3 land

This means you shoot in the middle of 2/3 = 1/3 in the image and then dmax is 1/3 of L (r = 1/3).

This means
$\Large n > \frac{FocalLength}{6}$

There are a few assumptions, here this is an example but which can be applied in many cases.

This means for instance that if you want to shoot landscape with a 24mm lens in these conditions, choose at least f#=4. With whatever sensor size !

With ration 1/2 sky , 1/2 land you have to be above f# = 2

You can find other simple applications, not only for hyperfocal as above.