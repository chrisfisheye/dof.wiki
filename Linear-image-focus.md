
# Interpretation

When we move the focus ring, we can notice that along a plane (or a line) the focus position in the image varies regularly (=linearly) with focus ring position. This is very visible when you activate **focus peaking**.

Also the dof scale has the same properties as in the the dof scale in the image : the front part of the dof is equal to the behind part. Which is exactly what happens also in the image !!!

<img src="..//dofscale.png" width=150>

What does this mean ??

> [!IMPORTANT]
>  **In the image, along a plane/line, the focus ring can be used as a focus point selector**


# Demonstration

We will use the same diagram used for the dof calculations.

![70f626d56295488c93e883494ff9a5f8](https://github.com/chrisfisheye/dof/assets/156583869/a949dd17-a980-455b-b465-0ba9dca90448)

Let's say O and A are 2 different focus points along a line at distance x and y.

We have for point O, if we note s0 the position of the focus plane relatively to the lens:

$\Large \frac{1}{f} = \frac{1}{x} + \frac{1}{s_0}$  

For point A, we note s1 the second position

$\Large \frac{1}{f} = \frac{1}{x} + \frac{1}{s_1}$  

This means:

$\Large \frac{1}{s_0} - \frac{1}{s_1} = \frac{1}{x} - \frac{1}{y}$

$\Large s_1 - s_0 = s_1 s_0 (\frac{1}{x} - \frac{1}{y})$

In non macro cases, s1 and s0 can be approximate with f, so we have 

> **Equation 1**: $\Large s_1 - s_0 = f^2 (\frac{1}{x} - \frac{1}{y})$

Let's see now how the distance OA is viewed in the image plance

Let's start by calculating d:

$\Large d = h (1-\frac {x}{y})$

We have to apply the magnification to calculate the distance l in the image plane:

> **Equation 2**: $\Large l = \frac {fh}{x} (1-\frac {x}{y}) = fh (\frac{1}{x} - \frac{1}{y}) $

By using equation 1 and 2 we have

$\Large l = (s_1 - s_0) \frac {f}{h}$
