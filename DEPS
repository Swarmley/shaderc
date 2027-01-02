use_relative_paths = True

vars = {
  'abseil_git':  'https://github.com/abseil',
  'google_git':  'https://github.com/google',
  'khronos_git': 'https://github.com/KhronosGroup',

  'abseil_revision': '5be22f98733c674d532598454ae729253bc53e82',
  'effcee_revision' : '9c2d5b0294c02eea0868392463b96ab92c438e68',
  'glslang_revision': '4f965dc84c1bbcfe95f2f3c2bba42b3a2c39f2e8',
  'googletest_revision': '4d92401b26ef192855e3604714c9b03a243c8526',
  're2_revision': 'f8d59480c652c6ced3de7de5a54f43769c6feb1a',
  'spirv_headers_revision': 'ce4f29cd5a7b810166292fcf2bb0f7fb9918c60e',
  'spirv_tools_revision': '4276f839c27e956aa71fe0e509b149070c3bfcfa',
}

deps = {
  'third_party/abseil_cpp':
      Var('abseil_git') + '/abseil-cpp.git@' + Var('abseil_revision'),

  'third_party/effcee': Var('google_git') + '/effcee.git@' +
      Var('effcee_revision'),

  'third_party/googletest': Var('google_git') + '/googletest.git@' +
      Var('googletest_revision'),

  'third_party/glslang': Var('khronos_git') + '/glslang.git@' +
      Var('glslang_revision'),

  'third_party/re2': Var('google_git') + '/re2.git@' +
      Var('re2_revision'),

  'third_party/spirv-headers': Var('khronos_git') + '/SPIRV-Headers.git@' +
      Var('spirv_headers_revision'),

  'third_party/spirv-tools': Var('khronos_git') + '/SPIRV-Tools.git@' +
      Var('spirv_tools_revision'),
}
