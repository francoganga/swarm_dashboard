project(
  'swarm_dashboard',
  'cpp',
  version: '0.1.0',
  default_options: [
    'cpp_std=c++17',
    'warning_level=2',
    'default_library=static',
  ],
)

imgui_dep = dependency('imgui', fallback: ['imgui', 'imgui_dep'])
curl_dep = dependency('libcurl')
sdl2_dep = dependency('sdl2')
gl_dep = dependency('gl')

executable(
  'swarm_dashboard',
  'src/main.cpp',
  dependencies: [
    imgui_dep,
    curl_dep,
    sdl2_dep,
    gl_dep,
  ],
)
