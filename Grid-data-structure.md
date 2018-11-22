# Grid structure
The THOR grid is a icosahedral grid, with each face of the icosahedron subdivided in triangles. (for details, see  [Mendonca, J.M., Grimm, S.L., Grosheintz, L., & Heng, K., ApJ, 829, 115, 2016](http://iopscience.iop.org/article/10.3847/0004-637X/829/2/115/meta)).

# Icosahedron vertices
Indices
[[https://github.com/exoclime/THOR-dev/blob/master/tools/rhomb_3d.png]]

The icosahedron has two poles on top and bottom, the 10 vertices in between lie on two circles. 

[[https://github.com/exoclime/THOR-dev/blob/master/tools/rhomb_circle_bottom.png]]
[[https://github.com/exoclime/THOR-dev/blob/master/tools/rhomb_circle_top.png]]

# Grid Layout
The grid is formed by square tiles, made out of two triangular faces of the icosahedron, for subdivision level 4. For higher subdivision the tiles are subdivided in squares


[[https://github.com/exoclime/THOR-dev/blob/master/tools/mesh_rhombi.png]]
