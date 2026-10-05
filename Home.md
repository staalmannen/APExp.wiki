Welcome to the APExp wiki!

The purpose of APExp is to provide a (temporary) build environment, where any POSIX software should be easy to configure and compile with minimal patching and manual intervention. To do this, APExp has diverged quite significantly from the original Plan9 APE on several points:

# APE libraries
Several APE libraries (libap, libbsd, libv, libnet, ...) have been merged into a single libap.a. In addition to this, a large portion of musl libc has been imported into this merged libap, and the sources have been re-organized into a directory structure resembling that of musl libc. Lately have bug fixes and complementations to the library been added using generative AI (especially Claude).

# Utilities
Since the main aim of the project is to let configure scripts run with minimal interuptions, we focus on _de facto_ standard utilities. This means that we have ported several utilities from GNU to Plan9: awk, bash, bison, coreutils, diffutils, flex, grep, make, patch, sed, tar. We also have some additional utilities from sbase.

# Archivers


# Additional libraries and utilities