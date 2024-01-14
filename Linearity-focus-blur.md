I wanted to proove the linearity of the size of the blur circle along the line between the near/far focus.

At the same time, this gives a much simpler demonstration !


![70f626d56295488c93e883494ff9a5f8](https://github.com/chrisfisheye/dof/assets/156583869/a949dd17-a980-455b-b465-0ba9dca90448)


View: [original size](https://1.img-dpreview.com/files/p/E~forums/67468647/70f626d56295488c93e883494ff9a5f8)

Here we just want to calculate the size of the blur circle s.

If y > x

Depending on the distance of the distant plane yand aperture a;

s = a(y-x)/y = a (1-x/y)
But instead of having a relation depending on y, we want it as a function of d which is the distance between the point O and the image of A on the focus plane.

BC = (x/y)h

d = h - (x/y)h

This means we have;

x/y = (h-d)/h
so s = a(1 - (h-d)/h)

Equation 1: s = (a/h) * d

The size of the blurry disk varies proportionnally with distance d

If y < x

Let me save some efforts but with the same logic we will find that

Equation 2: s = -(a/h) * d

d is the abscissa and will be negative

So the blurry disk size is proportional to distance d, anf of course equals 0 when d=0 (means no blur  on the focus plane)


But no. Things get even more interesting.

In the sensor plane the equation above is valid but now with

s the size of the blur (on the sensor)
d the distance (ion the sensor too).
a = f/n where n is the f#
We want the size blur to be inferior to a max.

(f/n) * dmax/h < smax
n > (f*dmax) / (h*smax)
We can express smax relatively ot the height of the sensor with a number k

smax = L/k (for instance k = 1600 gives acceptable resolution).
and let's express d in term of a ratio of the sensor Height

dmax = r * L
This gives the relation:

n > f * (k/h) * r
APPLICATION (the result is stuning...);

Let's say you stand up directly on the ground so in average the camera will be at height 1600mm so k/h = 1 (we will express distances in mm). This is a very common case.

Image you want a proportion 1/3 sky , 2/3 land

This means you shoot in the middle of 2/3 = 1/3 in the image and then dmax is 1/3 of L (r = 1/3).

This means n > f/3

There are a few assumptions, here this is an example but which can be applied in many cases.

This means for instance that if you want to shoot landscape with a 24mm lens in these conditions, choose at least f/8. With whatever sensor size !

With ration 1/2 sky , 1/2 land you have to be above f/4

You can find other simple applications, not only for hyperfocal as above.
View: [original size](https://1
![9db52c82c8a84201950ba74107715c70](https://github.com/chrisfisheye/dof/assets/156583869/97d00a9f-09a3-40c2-b8e0-20ec0da97d40)
.img-dpreview.com/files/p/E~forums/67468647/9db52c82c8a84201950ba74107715c70)

Of course now no need for the previous demonstration, this also demonstrates that we simply need to focus at the midpoint (in the image).

Looks good ? This is simple in fact.