project('singularity-messages', 'c',
  version: '0.1.0',
  meson_version: '>= 0.59.0'
)

i18n = import('i18n')
add_project_arguments('-DGETTEXT_PACKAGE="singularity-messages"', language: 'c')
subdir('po')

foundation_binary = get_option('foundation_binary')

if get_option('legacy_vala')
  add_languages('vala', native: false)

  gtk_dep    = dependency('sit-1')
  gee_dep    = dependency('gee-0.8')
  gio_dep    = dependency('gio-2.0')
  soup_dep   = dependency('libsoup-3.0')
  json_dep   = dependency('json-glib-1.0')
  peas_dep   = dependency('libpeas-2')

  libsingularity_dep = dependency('singularity-1.0',
    fallback: ['libsingularity', 'libsingularity_dep']
  )

  if not meson.is_subproject() and libsingularity_dep.type_name() == 'internal'
    libsingularity_vapi_dir = join_paths(meson.project_build_root(), 'subprojects', 'libsingularity')
    add_project_arguments(['--vapidir=' + libsingularity_vapi_dir], language: 'vala')
  endif

  core = files(
    'legacy/src/store.vala',
    'legacy/src/engine.vala',
    'legacy/src/providers/rest.vala',
    'legacy/src/providers/talk.vala',
    'legacy/src/providers/google_chat.vala',
    'legacy/src/providers/teams.vala',
    'legacy/src/providers/sms.vala',
    'legacy/src/providers/modem.vala',
    'legacy/src/providers/nearby.vala',
    'legacy/src/providers/socket.vala',
    'legacy/src/providers/groups.vala',
  )

  deps = [gtk_dep, gee_dep, gio_dep, soup_dep, json_dep, peas_dep, libsingularity_dep]

  executable('singularity-messages',
    core + files(
      'legacy/src/agent_intents.vala',
      'legacy/src/hub_bridge.vala',
      'legacy/src/notifier.vala',
      'legacy/src/widgets.vala',
      'legacy/src/composer.vala',
      'legacy/src/new_conversation.vala',
      'legacy/src/new_group.vala',
      'legacy/src/search.vala',
      'legacy/src/window.vala',
      'legacy/src/app.vala',
    ),
    dependencies: deps,
    install: true
  )

  engine_test = executable('engine-test', core + files('legacy/tests/engine_test.vala'), dependencies: deps)
  test('engine', engine_test, env: ['GSETTINGS_BACKEND=memory', 'MESSAGES_TEST_DIR=' + meson.current_build_dir()])

  shared_module('messages-echo',
    files('legacy/examples/echo/echo_provider.vala'),
    dependencies: deps,
    install: false
  )
  configure_file(input: 'legacy/examples/echo/echo.plugin', output: 'echo.plugin', copy: true)
elif foundation_binary == ''
  foundationc = find_program('foundationc')
  run_command('foundation', 'package', 'prepare', meson.current_source_dir() / 'singularity-messages', check: true)
  custom_target('singularity-messages',
    output: 'singularity-messages',
    command: [foundationc, 'build', meson.current_source_dir() / 'singularity-messages',
              '--backend', 'llvm', '-o', '@OUTPUT@'],
    build_always_stale: true,
    build_by_default: true,
    install: true,
    install_dir: get_option('bindir')
  )
else
  install_data(foundation_binary,
    rename: 'singularity-messages',
    install_mode: 'rwxr-xr-x',
    install_dir: get_option('bindir')
  )
endif

service_conf = configuration_data()
service_conf.set('bindir', get_option('prefix') / get_option('bindir'))
configure_file(
  input: 'data/dev.sinty.messages.service.in',
  output: 'dev.sinty.messages.service',
  configuration: service_conf,
  install: true,
  install_dir: get_option('datadir') / 'dbus-1' / 'services'
)

install_data('data/dev.sinty.messages.desktop',
  install_dir: get_option('datadir') / 'applications'
)

install_data('data/capabilities/dev.sinty.Messages1.ini', 'data/capabilities/dev.sinty.Collab.Message1.ini',
  install_dir: get_option('datadir') / 'singularity' / 'capabilities'
)

install_data('data/dev.sinty.messages.search.ini',
  install_dir: get_option('datadir') / 'singularity' / 'search-providers'
)

install_data('data/share-targets/dev.sinty.messages.send.ini',
  install_dir: get_option('datadir') / 'singularity' / 'share-targets'
)

install_data('data/icons/dev.sinty.messages.svg',
  install_dir: get_option('datadir') / 'icons' / 'hicolor' / 'scalable' / 'apps'
)

iride = find_program('iride', required: get_option('iride'))
if iride.found()
  custom_target('iride-icon',
    input: 'data/icons/iride/iride.json',
    output: 'dev.sinty.messages.iride',
    depend_files: files(
      'data/icons/iride/layers/000.svg',
      'data/icons/iride/layers/001.svg',
      'data/icons/iride/layers/002.svg',
      'data/icons/iride/layers/003.svg',
      'data/icons/iride/layers/004.svg',
      'data/icons/iride/layers/005.svg',
      'data/icons/iride/layers/006.svg',
      'data/icons/iride/layers/007.svg',
      'data/icons/iride/layers/008.svg',
      'data/icons/iride/layers/009.svg',
      'data/icons/iride/layers/010.svg',
    ),
    command: [iride, 'build', meson.current_source_dir() / 'data' / 'icons' / 'iride', '@OUTPUT@'],
    install: true,
    install_dir: get_option('datadir') / 'icons' / 'hicolor' / 'scalable' / 'apps'
  )
endif

install_subdir('guide/C',
  install_dir: get_option('datadir') / 'singularity' / 'help'
)
