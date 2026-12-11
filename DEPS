use_relative_paths = True

vars = {
  'abseil_git':  'https://github.com/abseil',
  'google_git':  'https://github.com/google',
  'khronos_git': 'https://github.com/KhronosGroup',

  'abseil_revision': '5be22f98733c674d532598454ae729253bc53e82',
  'effcee_revision' : '1ceeb9a96e248dd1cc457c88a5f4de5e03519ff8',
  'glslang_revision': 'b55394ed24dd3777debe889e6d891b170d188697',
  'googletest_revision': 'fcf5529f043a9f445af921815a8013577a69ed75',
  're2_revision': 'f8d59480c652c6ced3de7de5a54f43769c6feb1a',
  'spirv_headers_revision': '7944ae8122329d77f6618b5984bd95335828eb1a',
  'spirv_tools_revision': '9c5bc9d91a93e80d07d5c175b2a69ebbe8d43db0',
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
