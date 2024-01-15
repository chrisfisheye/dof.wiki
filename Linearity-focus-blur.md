Here is the demonstration of linearity of the blur circle size along the line between the near/far focus.

We represent here the focus plane and a distant plane. Any point in the distant plane will be blurry. The camera is pointing down to demonstrate the general case, it may not be parallel to the plane.

![70f626d56295488c93e883494ff9a5f8](https://github.com/chrisfisheye/dof/assets/156583869/a949dd17-a980-455b-b465-0ba9dca90448)


View: [original size](https://1.img-dpreview.com/files/p/E~forums/67468647/70f626d56295488c93e883494ff9a5f8)

Here we just want to calculate the size of the blur circle s in the focus plane.

## If y > x

Depending on the distance of the distant plane y and aperture a;

### s = $a \frac{y-x}{y} = a (1 - \frac{x}{y})$

But instead of having a relation depending on y, we want it as a function of d which is the distance between the point O and the image of A in the focus plane.

### $BC = \frac{x}{y}h$

### $d = h - \frac{x}{y}h$

This means we have;

### $\frac{x}{y} = \frac{h-d}{h}$  

 so 

### $s = a(1 - \frac{h-d}{h})$

> ### **Equation1: $s = \frac{a}{h}d$**

The size of the blurry disk varies proportionnally with distance d.  

s and d are lengths in the focus plane but we have the same relation in the sensor plane because there is just a constant scaling factor x/f.

This means :
  
### $s_1 = \frac{a}{h}d_1$

if s1 and d1 are the distances in the sensor plane.

## If y < x

Let me save some efforts but with the same logic we will find that

> ### **Equation2: $s = -\frac{a}{h}d$**

d is the abscissa and will be negative

So the blurry disk size is proportional to distance d, anf of course equals 0 when d=0 (means no blur  on the focus plane)

It will look like this function, the blur circle size is 0 at the focus plane:

<img src="https://github.com/chrisfisheye/dof/assets/156583869/15ca36c9-b0f8-409a-b80c-9b19bd6f7693" width="300">

To illustrate this, here is what happens with the blur magnified. If focused between the 2 lines, the blur size is 0 at the focus plane and then it changes gradually with the distance to it.

![blur](https://github.com/chrisfisheye/dof/assets/156583869/a293c455-9ea4-410e-a4bc-3e4722226a5e)


