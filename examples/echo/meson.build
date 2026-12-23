project('messages-echo', version: '0.1.0', meson_version: '>= 0.59.0')

foundationc = find_program('foundationc')
plugin_dir = get_option('libdir') / 'singularity' / 'app-plugins' / 'messages' / 'echo'

custom_target('messages-echo',
  output: 'libmessages-echo.so',
  command: [foundationc, 'build-library', meson.current_source_dir(), '--backend', 'llvm', '-o', '@OUTPUT@'],
  build_always_stale: true,
  build_by_default: true,
  install: true,
  install_dir: plugin_dir
)

install_data('echo.plugin', install_dir: plugin_dir)
