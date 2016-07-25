# Functions

#### Graphics()
#### ~Graphics()
#### bool Initialize(int width, int height)
#### void Update(unsigned int dt)
#### void Render()
  
# Variables

#### Camera *m_camera
The camera for the scene.

#### Shader *m_shader
The shader for the scene. Used to compile and add in variables from CPU to GPU.

#### GLint m_projectionMatrix
This is used to point to the location of the projection in the shader.

#### GLint m_viewMatrix
This is used to point to the location of the view in the shader.

#### GLint m_modelMatrix
This is used to point to the location of the model in the shader.

#### Object *m_object
The square object in the scene.

# Notes
