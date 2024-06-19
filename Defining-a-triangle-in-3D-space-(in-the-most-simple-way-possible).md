In the original cube code [saatvikrao](https://github.com/saatvikrao) had an elegant way of describing each face of the cube with just 3 floats and the ascii charactor to paint the face with.

`void calculateForSurface(float cubeX, float cubeY, float cubeZ, int ch)`

In a general sense, a rectangle would take 12 floats to describe (4 points with an <X,Y,Z> for each one).
There were some limitations on what kind of squares that code could make but I like the way xhe did it.

I was thinking for our Octahedron code we could start by just making a point struct and passing 3 points to the face drawing function.
Once we have it working we can try to figure out ways to describe the faces of the octahedron more elegantly.

I was thinking about 3D coordinate systems that use tetrahedrons and octahedrons instead of cubes to fill space.

![image](https://github.com/pstaight/Spinning-Octahedron/assets/8483161/8f428192-ef70-4604-ab50-1607329b7669)

There is probably a way to describe each face with fewer than 9 floats, perhaps involving complex number analogues.

The [dragon curve](https://en.wikipedia.org/wiki/Dragon_curve) is a space filling fractal which could be worth understanding in order to solve this problem.

