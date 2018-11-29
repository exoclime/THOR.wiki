# Grid structure
The THOR grid is a icosahedral grid, with each face of the icosahedron subdivided in triangles. (for details, see  [Mendonca, J.M., Grimm, S.L., Grosheintz, L., & Heng, K., ApJ, 829, 115, 2016](http://iopscience.iop.org/article/10.3847/0004-637X/829/2/115/meta)).

# Icosahedron vertices
Indices of the icosahedron. Those will be the vertices with pentagon pentagon neighbours (only 5 neighbours instead of 6) and are the primary indices before starting subdivision.
[[https://github.com/exoclime/THOR-dev/blob/master/tools/rhomb_3d.png]]

To build a icosahedron, take two poles on top and bottom, the 10 vertices in between lie on two circles on a pentagon, with opposite orientation. 

Bottom circle
[[https://github.com/exoclime/THOR-dev/blob/master/tools/rhomb_circle_bottom.png]]

Top circle
[[https://github.com/exoclime/THOR-dev/blob/master/tools/rhomb_circle_top.png]]

# Subdivision
Then the each face is subdivided in triangles a specified number of times. Between 4 and 7, depending on the subdivision level `glevel`. 
[[https://github.com/exoclime/THOR-dev.wiki/blob/master/images/mesh_refinement.png]]

* `glevel = 4`, 4 subdivisions, 16x16 vertices per 2 triangular faces. 2562 vertices in rhomboid.
* `glevel = 5`, 5 subdivisions,  vertices per 2 triangular faces. 2562 vertices in rhomboid.
# Grid Layout
The grid is formed by square tiles, made out of two triangular faces of the icosahedron, for subdivision level 4. For higher subdivision the tiles are subdivided in squares again, so that we always work with tiles of 16x16 vertices. 


[[https://github.com/exoclime/THOR-dev/blob/master/tools/mesh_rhombi.png]]
