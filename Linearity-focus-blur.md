Here is the demonstration of linearity of the blur circle size along the line between the near/far focus.

We represent here the focus plane and a distant plane. Any point in the distant plane will be blurry. The camera is pointing down to demonstrate the general case in the direction of the large arrow, it may not be parallel to the plane.

![70f626d56295488c93e883494ff9a5f8](https://github.com/chrisfisheye/dof/assets/156583869/a949dd17-a980-455b-b465-0ba9dca90448)


View: [original size](https://1.img-dpreview.com/files/p/E~forums/67468647/70f626d56295488c93e883494ff9a5f8)

Let's take a point A which is at distant y. 

Here we just want to calculate the size of the blur circle for this point. .

## If y > x

Depending on the distance of the distant plane y and aperture a;

$\Large s = a \times m \times (1-\frac{x}{y})$
This formula can be found [here](https://en.wikipedia.org/wiki/Depth_of_field#Foreground_and_background_blur)

m is the magnification at the subject plane, which is  f/(x-f) (f being the focal length).

We calculate the image of the point A, not directly on the sensor plane but in the focus plane.

We will express the position of this point A relatively to point O, so we calculate the distance BC
 


$\Large BC = \frac{x}{y}h$

$\Large d = h - \frac{x}{y}h$

This means we have;

$\Large \frac{x}{y} = \frac{h-d}{h}$  

 so 

$\Large s = a \times m \times (1 - \frac{h-d}{h})$

$\Large s = m \times \frac{a}{h}d$

The size of the blurry disk varies proportionally with distance d.  

d is seen on the sensor with a length that we will call d<sub>s</sub> = d * m 

This means :
  
>  **Equation1:: $\Large s = \frac{a}{h}d_s$**

Interpretation:

We can represent  now how the blur size varies when A moves along the line. The key point is that this A position is seen on the sensor (<=>in the image), **the relation is valid in the image**. 

O is simply the point of the line in the focus plane where the blur size is 0. 

## If y < x

Let me save some efforts but with the same logic we will find that

>  **Equation2: $\Large s = -\frac{a}{h}d_s$**

d<sub>s</sub> is the abscissa and will be negative.

So the blurry disk size is proportional to distance d, anf of course equals 0 when d=0 (means no blur  on the focus plane)

It will look like this function, the blur circle size is 0 at the focus plane:

<img src="https://github.com/chrisfisheye/dof/assets/156583869/15ca36c9-b0f8-409a-b80c-9b19bd6f7693" width="300">

To illustrate this, here is what happens with the blur magnified. If focused between the 2 lines, the blur size is 0 at the focus plane and then it changes gradually with the distance to it *in the image*.

![blur](https://github.com/chrisfisheye/dof/assets/156583869/a293c455-9ea4-410e-a4bc-3e4722226a5e)


