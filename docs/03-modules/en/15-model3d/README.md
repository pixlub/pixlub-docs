# 3D

| Module | Description | API |
| --- | --- | --- |
| [3D model](./model3d/README.md) | Imports a 3D model (GLB, GLTF, OBJ, FBX, STL): materials and animation. Its view is chosen with a “3D camera”; it is merged onto an image with “3D model merge”. | — |
| [3D model merge](./model3dMerge/README.md) | Renders a 3D model and overlays it on an image: position, rotation, scale. | — |
| [3D shape](./shape3d/README.md) | Creates a basic 3D object (cube, plane, sphere, cylinder, cone, torus): mesh, transform, and one material per face, set in place or connected from a Material node. | — |
| [3D deformation](./deform3d/README.md) | Deforms a 3D object of the graph: flag wind, bend, twist, wave, noise or taper. Wind, wave, noise and twist move on their own over time, in a seamless loop. | — |
| [3D scene](./scene3d/README.md) | The Merge of 3D: gathers several 3D objects of the graph into one. Each object keeps its materials and animation, and gets its position, rotation and scale in the list. | — |
| [3D subdivide](./subdivide3d/README.md) | Cuts the facets of a 3D object of the graph, and rounds it when smoothing is raised: more detail for a deformation or a displacement, softened edges. | — |
| [3D displace](./displace3d/README.md) | Sculpts a 3D object of the graph with an image: each point of the mesh moves out or in according to the brightness of the texture at that place. An animated texture makes the relief move. | — |
| [3D repeat](./repeat3d/README.md) | Copies a 3D object of the graph along a line, around a circle or over a grid: a staircase, a crown, a wall of cubes, without rebuilding the mesh of each copy. | — |
| [3D particles](./particles3d/README.md) | Scatters a 3D object of the graph into particles: emission shape (point, square, circle, cube, sphere or 3D path), launch, gravity, ground, rotation, size and color over life. The animation loops seamlessly. | — |
| [3D path](./path3d/README.md) | Draws a path in space: points joined by a curve, open or looped, or a ready-made path (circle, spiral, wave, knot). To connect to 3D particles so they follow it. | — |
| [3D camera](./camera3d/README.md) | Gives a 3D model its view: camera positioning (orbit, fixed view or free), distance, focal length and lighting. The model comes out with this view, ready to be merged onto an image. | — |
