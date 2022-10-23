# Rootfs

It runs the init-program just fine, the debug-led on the rpi3 blinks, but everything seems to work well, I'll deal with it later.

Running the kernel with `init=/bin/sh` doesn't work, as the sysem seems to just hang. Could just be that it needs some initialization,
which is done by the clfs bootscripts, so perhaps using an initramfs could solve this?

## Pitfalls

 * When merging the rootfs to format the partitions with is, the nix web symlinks is difficult to work with.
   * Ended up creating a script to follow symlinks for links to `/nix/store`, as we want to keep the relative symlinks that will work on the system.
 * When creating binaries for the system, you may end up with the cross-compiled binaries shadowing binaries for your system.
 * When joining symlinks, directory-links are not merged.
   * So make sure all relevant diretories are "true" diretories, and only files are symlinked.
