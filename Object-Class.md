# Functions

#### Object()


#### ~Object()


#### void Update(unsigned int dt)
Updates the angle and will rotate the model accordingly with some help from GLM.

#### void Render()


#### glm::mat4 GetModel()
Returns the model of the object.
  
# Variables

#### glm::mat4 model
The model matrix of 4x4 that represents the object in space.

#### std::vector<Vertex> Vertices
The buffer of each vertex in the object.

#### std::vector<unsigned int> Indices
The buffer to hold Indices of the cube. All objects are made up of vertices and this list is what connection each vertex has in order to form a triangle.

#### GLuint VB
The value that will point to the list of vertices in the GPU.

#### GLuint IB
The value that will point to the list of indices in the GPU.

#### float angle
Used to rotate the cube throughout time.

# Notes
