## Hold a 3D View Steady while Rotating the Phone

Here I'll introduce how to hold a 3d view steady while rotating the phone, that is, we want to rotate the 3d view while the phone rotates so that the 3d view keeps the same orientation with respect to the real world.

This article illustrates how this is achieved using **React Native** and an **iPhone**.

### General Idea
First we get the rotation data from the sensors of iPhone, then we calculate the correct rotation to be applied to the 3d view, and finally we apply this rotation to the 3d view.

I'm using React Native, and getting the data is little bit tricky because of the lack of native modules support. So I created the native module myself. Refer to my other post on this.

The class for rotation in iPhone is [CMAttitude](https://developer.apple.com/documentation/coremotion/cmattitude?language=objc), and it outputs rotation data in three different ways: Eulerian Angles, Rotation Matrix, and Quaternion. 

React Native components, for example `View`, accepts the style of [transform](https://facebook.github.io/react-native/docs/transforms.html) where you can specify something like `[{rotateX: '1rad'}, {rotateY: '1rad'}, {rotateZ: '0rad'}]`, and thus the view can be rotated 3d. This is called rotation by Eulerian Angles.

The only problem left is transforming the rotation data from iPhone to the rotation in the right form for the 3d view. **It took me a lot longer than I thought.** In the next section I'll introduce those three different ways of representing rotation and 

### Rotation Matrix and Quaternion

Eulerian Angles, Rotation Matrix, and Quaternion can be converted to each other. But let's first forget about Eulerian Angles and talk about Rotation Matrix and Quaternion, which are conceptually more clear.

In the 2D case, we have Euler's formula:

```math
e^{i\theta} = \cos \theta + i \sin \theta
```

representing a counter-clockwise rotation of $`\theta`$, and this complex number can be represented using a matrix:

```math
\begin{pmatrix} \cos \theta & -\sin \theta \\ \sin \theta & \cos \theta \end{pmatrix}
```

which gives us the 2D rotation matrix.

3D rotation matrix is just the $`3\times 3`$ equivalent of the above. We also have a 3D equivalent of Euler's formula:

```math
e^{{\frac {\theta }{2}}{(u_{x}\mathbf {i} +u_{y}\mathbf {j} +u_{z}\mathbf {k} )}}=\cos {\frac {\theta }{2}}+(u_{x}\mathbf {i} +u_{y}\mathbf {j} +u_{z}\mathbf {k} )\sin {\frac {\theta }{2}} \equiv \mathbf {q}
```

We define this kind of vector with one scalar part $`\mathbf{1}`$, and $`\mathbf{i}`$, $`\mathbf{j}`$, $`\mathbf{k}`$ as a Quaternion. We usually represents the quaternion with the notation $`\mathbf{q} = w + x \mathbf{i} + y \mathbf{j} + k \mathbf{k}`$. A unit quaternion in the euler's formula equivalent above represents a rotation of $`\theta`$ around the vector $`(u_x, u_y, u_z)`$. Note that all quaternions in this context have to be (normalized to) unit quaternions. Here is a [Demo Website](http://quaternions.online/) to help you get the idea of Quaternion.

Read [this article](http://www.boris-belousov.net/2016/05/31/change-of-basis/#change-of-coordinates-of-a-vector), which is a great introduction to change of basis and linear transformation. 

Then read [this article](http://www.boris-belousov.net/2016/12/02/quat-change-basis/) about Quaternion and change of basis. A very helpful quote from the article goes as the following:

> Let’s clarify terminology a bit. There is no such thing as orientation; there are only rotations. So, when you want to describe “orientation” in the folk sense, you specify a rotation that aligns the base frame with the frame you are interested in.

As in the iPhone's case, we can choose the initial attitude reference (base frame) in Objective-C from some options. The choice I made is that the initial orientation of the phone is X axis pointing to magnetic north and Z axis pointing vertically up. If things are still totally a mess now, go read the wikipedia pages for [Rotation Matrix](https://en.wikipedia.org/wiki/Rotation_matrix) and [Quaternion](https://en.wikipedia.org/wiki/Quaternions_and_spatial_rotation).

At any time, the phone outputs a quaternion $`q`$, representing the free frame $`F`$ (orientation) relative to the base frame $`B`$ (initial reference frame). After this rotation, the phone, or the screen of the phone, is at the current frame. What we want to derive is $`q_v'`$, defined as the quaternion (rotation) in the free frame to rotate the 3d view back to the same orientation as it was with respect to the base frame.

We use $`q_v`$ to denote the equivalent of $`q_v'`$ in the base frame. We also define rotation matrix $`T`$ as the basis of $`F`$ in basis $`B`$. Then according to the articles above, we have the following:

We want the orientation of a ball in the phone to be always the same as the orientation. So after the phone rotates $`q`$, want kind of eulerian angle transformation should the ball go through?

Let $`q`$ be the quaternionic coordinates (i.e., four real numbers) of the rotation $`R`$ expressed in the base frame $`B`$. Let $`q'`$ be the coordinates of $`R`$ expressed in the free frame $`F`$. If $`T`$ is the matrix of basis $`F`$ in basis $`B`$. We have:

```math
q_v' = \text{quat} \left(  T^{-1} \text{mat}(q_v) T \right) = \text{quat} \left(  T^T \text{mat}(q_v) T \right)
```

where $`\text{quat}`$ is the conversion from a rotation matrix to a quaternion, and $`\text{mat}`$ is the conversion from a quaternion to a rotation matrix. Note that the inverse of a transformation matrix is the same as the transpose, and it is the counter operation of this rotation. You can refer to [this website](http://www.euclideanspace.com/maths/geometry/rotations/conversions/matrixToQuaternion/index.htm) for the conversion between rotation matrix and quaternion, but we don't really need to know the details here. What we also know is that 

```math
T=\text{mat}(q)
```

because $`q`$ is the quaternion that rotates the phone from base frame $`B`$ to free frame $`F`$; and also

```math
q_v = q^{-1}
```

because from at base frame, we want to apply the inverse rotation to put the 3D view to its initial orientation. By combining the equations together and applying the properties of rotation matrix and quaternion, we get the following result we desire:

```math
q_v' = q^{-1}
```

Moreover, if we want to change the rotation of this 3d view to be always of $`q_0`$ relative to the base frame. Then we have to apply rotation $`q_0'`$ on top of $`q_v'`$.

```math
q_0' q_v' = \text{quat} \left(  T^T \text{mat}(q_0) T \right) q^{-1}
```

Note that when the 3d view has no orientation relative to the base frame, that is, $`q_0 = (1, 0, 0, 0)`$, we do see that $`q_0' q_v'`$ becomes the same as $`q_v'`$.

### Eulerian Angles

We've got the rotation we want to apply to the 3d view in its quaternion form $`q_v' = q^{-1}`$. The last thing to do is to convert it to the eulerian angles of `rotateX`, `rotateY`, and `rotateZ`. This is where you want to **BE REALLY CAREFUL**.

Read this [introduction to Eulerian Angles](http://www.euclideanspace.com/maths/geometry/rotations/euler/index.htm). We use 9 numbers to describe rotation with Rotation Matrix, 4 numbers with Quaternion, but only 3 numbers with Eulerian Angles, so there must be some information that's missing from the 3 numbers. It turns out there are many types (configurations) of Eulerian Angles:

1. Order of combining angles. The common ones are XYZ, ZYX, and YZX.
2. Relative to rotating object or absolute coordinates. Here it is only relative to absolute coordinates.
3. Left or right hand rotation around the axis. If your the thumb of your right hand points to the positive of an axis, then if the rotation goes the same direction as your other four right hand fingers, then it is right hand rotation. 
4. Coordinate system. Left hand or right hand.
5. Notation for angles. It could be `pitch, roll, yaw`, `heading, attitude, bank` or lots of other names.

The iOS outputs Eulerian Angles named `pitch`, `roll`, `yaw` respectively for the `X`, `Y`, `Z` axes. The `X` axis goes to the right side of the screen; the `Y` axis goes to the top of the screen; the `Z` axis goes to your face. The order is "ZYX", and it uses right hand rotation. Yet this is just for your reference, since we are not using the pitch, roll, yaw output from iOS.

The css 3d transform uses a different kind of Eulerian Angles, as illustrated from the following graph, taken from [this pretty good reference](https://tympanus.net/codrops/css_reference/rotate3d/).

![css-rotation](https://codropspz-tympanus.netdna-ssl.com/codrops/wp-content/uploads/2014/12/rotate3d.png) 

It uses left hand coordinates system and left hand rotation. The order of combining angles is different between web css3 and react native. On the internet some people say the css3 transform operations executes from left to right, but others say it is from right to left. I haven't fully researched so I have no idea. Yet for React Native [transform](https://facebook.github.io/react-native/docs/transforms.html), we have to specify the operations in a javascript array like `[{rotateX: '1rad'}, {rotateY: '1rad'}, {rotateZ: '0rad'}]`. I inspected the source code and I'm quite sure it executes with the order in the array.

So from the last section, we have a quaternion to represent the rotation. To transform the 3d view correctly in React Native, we just have to convert the quaternion to Eulerian Angles with left hand coordinates system, left hand rotation, and some order of combining angles (we have to apply the same order in the transform styles).

I took the conversion code from [here](http://www.euclideanspace.com/maths/geometry/rotations/conversions/quaternionToEuler/) (a seemingly trustworthy source), which converts quaternion to `heading (Y axis)`, `attitude (Z axis)`, and `bank (X axis)`, in a right hand coordinates system, with right hand rotation, and combining in the `YZX` order. Then convert the result to React Native transform as 
```
[
	{rotateY: `${heading}rad`},
	{rotateZ: `${-attitude}rad`},
	{rotateX: `${-bank}rad`},
]
```

### More (CureBPPV)

Now we want the following for our CureBPPV application. When the user holds the phone and hits the `ready` button, we note down this quaternion as the initial quaternion $`q_{init}`$, which also uses X magnetic north Z vertical up as reference frame `Frame0`. We can also view $`q_{init}`$ as transforming the reference frame to `Frame1`. Then we get from props a rotation quaternion $`q_r`$, which denotes the rotation to rotate the phone from that initial orientation (set when ready) to the correct orientation for treatment, based on the reference frame `Frame1`. We use `Frame1` as the reference for $`q_r`$ because it makes it easier to adjust parameters to get the correct treatment position.

Then the problem is we want to represent $`q_0`$ (in `Frame0`) using $`q_{init}`$ (in `Frame0`) and $`q_r`$ (in `Frame1`). And note that the transformation from `Frame0` to `Frame1` is $`q_{init}`$.

```math
q_0 = q_r^{Frame0} q_{init}
```
```math
q_r^{Frame0} = \text{quat} \left( T \text{mat}(q_r) T^T \right)
```

where $`T = \text{mat}(q_{init})`$


### TL;DR

You get the Quaternion output $`q`$ from the phone denoting the rotation of the phone relative to the base frame. You want the 3d view to hold an orientation that's $`q_0`$ rotation to the base view. The final quaternion to be applied to the 3d view with in free frame will be.

```math
q_0' q_v' = \text{quat} \left(  T^T \text{mat}(q_0) T \right) q^{-1}
```

```javascript
const q = ...; // Quaternion from phone rotation
const q0 = new Quaternion(w0, x0, y0, z0); // some constant orientation for the 3d view
const T = q.toRotationMatrix();
const T0 = q0.toRotationMatrix();
const qFinal = T.T().times(T0).times(T).toQuaternion().times(q.inverse());
const { heading, attitude, bank } = qFinal.toEulerianAngles(); // as taken from http://www.euclideanspace.com/maths/geometry/rotations/conversions/quaternionToEuler/
const style = {
	transform: [
		{rotateY: `${heading}rad`},
		{rotateZ: `${-attitude}rad`},
		{rotateX: `${-bank}rad`},
	]
}
```