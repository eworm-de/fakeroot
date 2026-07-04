# Translated man pages for locale _po4a_lang (set by parent doc/meson.build).
# Outputs are flat here; Meson places them in builddir/doc/<lang>/.
# po4a --no-update regenerates translations without touching PO/POT files.
# We pass --destdir @OUTDIR@/<lang> so po4a's $lang/ subdir resolves to @OUTDIR@.
custom_target(
  'translate-' + _po4a_lang,
  input : [
    meson.project_source_root() / 'doc' / 'po4a' / 'po4a.cfg',
    meson.project_source_root() / 'doc' / 'po4a' / 'po' / _po4a_lang + '.po',
    meson.project_source_root() / 'doc' / 'po4a' / 'addendum.1.' + _po4a_lang,
    meson.project_source_root() / 'doc' / 'faked.1',
    meson.project_source_root() / 'doc' / 'fakeroot.1',
  ],
  output : ['faked.1', 'fakeroot.1'],
  command : [
    po4a,
    '--no-update',
    '-k', '0',
    '--target-lang', _po4a_lang,
    '--variable', 'srcdir=' + meson.project_source_root() / 'doc' / '',
    '--destdir', '@OUTDIR@' / '..',
    '@INPUT0@',
  ],
  build_by_default : true,
  install : true,
  install_dir : get_option('mandir') / _po4a_lang / 'man1',
)
