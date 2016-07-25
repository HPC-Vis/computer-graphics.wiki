# Functions

Graphics();
~Graphics();
bool Initialize(int width, int height);
void Update(unsigned int dt);
void Render();
std::string ErrorString(GLenum error);
  
# Variables

Camera *m_camera;
Shader *m_shader;
GLint m_projectionMatrix;
GLint m_viewMatrix;
GLint m_modelMatrix;
Object *m_object;

# Notes
