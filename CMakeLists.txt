# SPDX-License-Identifier: MIT

if(CONFIG_EYELASH_DEBOUNCE_ADJUST)
  target_sources(app PRIVATE
    src/debounce/eyelash_debounce.c
    src/behaviors/behavior_debounce_adjust.c
  )
  target_include_directories(app PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/include)
  # Intercept every kscan driver's debounce update and substitute the runtime
  # value instead of the compile-time one, without patching ZMK itself.
  # Only link-wrap on halves that actually compile zmk_debounce (peripherals);
  # central dongle still needs the custom setting, relay and +/- behaviors.
  if(CONFIG_ZMK_DEBOUNCE)
    target_link_options(app PRIVATE "-Wl,--wrap=zmk_debounce_update")
  endif()
endif()
