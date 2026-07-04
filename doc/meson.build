# doc/meson.build — man page installation

# Install the English man pages directly from source.
install_man(['faked.1', 'fakeroot.1'])

# =========================================================================
# Translated man pages via po4a-translate
# =========================================================================
po4a = find_program('po4a', required: false)

if po4a.found()
  foreach _po4a_lang : ['de', 'es', 'fr', 'nl', 'pt', 'ro', 'sv']
    # subdir() inherits parent variables (_po4a_lang, po4a).
    # Inside, custom_target outputs are flat and land in builddir/doc/$lang/.
    subdir(_po4a_lang)
  endforeach
else
  warning('po4a not found; translated man pages will not be generated')
endif
