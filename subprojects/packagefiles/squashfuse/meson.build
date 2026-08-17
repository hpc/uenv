# Custom meson build for squashfuse (vasi/squashfuse 0.6.2).
#
# Upstream squashfuse ships an autotools build only, so - like the OpenSSL
# subproject - this repo overlays its own build. Unlike OpenSSL this is a
# native meson build (the source set is tiny and the only generated inputs are
# swap.{h,c}.inc from gen_swap.sh and a synthesized config.h), which keeps the
# static-linking and dependency-ordering guarantees the rest of the tree relies
# on.
#
# Only the low-level library (libsquashfuse_ll) is built, with the zstd and
# zlib compression backends. This mirrors the flags the old install script
# passed to ./configure: --disable-high-level --without-lzo --without-lz4
# --with-zstd. The high-level FUSE interface and the squashfuse_ll CLI
# (ll_main.c) are not needed: src/uenv/rootless.cpp links the ll library and
# drives the fuse session loop itself.

project('squashfuse', 'c',
        version: '0.6.2',
        meson_version: '>=1.4',
        default_options: ['warning_level=0', 'werror=false',
                          'default_library=static'])

cc = meson.get_compiler('c')

fuse_dep = dependency('fuse3', required: true)
zstd_dep = dependency('libzstd', required: true)
zlib_dep = dependency('zlib', required: true)

#
# swap.h.inc / swap.c.inc are generated from squashfs_fs.h by gen_swap.sh.
# The core object files depend on swap.h.inc (see the upstream Makefile.am).
#
sh = find_program('sh', required: true)
gen_swap = files('gen_swap.sh')
squashfs_fs_h = files('squashfs_fs.h')
swap_inc = custom_target('swap-inc',
    output: ['swap.c.inc', 'swap.h.inc'],
    # gen_swap.sh writes swap.c.inc to stdout and swap.h.inc to the current
    # directory. Run it from the directory that holds the declared outputs so
    # swap.h.inc lands there; the script and its input are passed by absolute
    # path so the cd does not break their relative locations.
    command: [sh, '-c',
              'cd "@OUTDIR@" && SED=sed sh "@0@" "@1@" > swap.c.inc'.format(
                  gen_swap[0].full_path(), squashfs_fs_h[0].full_path())])

#
# Synthesize config.h. Autotools would probe the host; here we hard-code the
# values that hold on the Linux glibc HPC targets uenv supports, matching the
# feature set the old ./configure invocation selected.
#
conf = configuration_data()
conf.set('FUSE_USE_VERSION', 32)
conf.set('SQFS_MULTITHREADED', 1)
# fuseprivate.c (the usage banner) references PACKAGE_STRING / PACKAGE_NAME, so
# those are defined. VERSION is deliberately omitted: this config.h is
# force-included into consumer TUs (see below) and a bare VERSION macro clashes
# with another subproject's config.h (libarchive defines VERSION too) under
# -Werror. Nothing squashfuse builds here uses VERSION.
conf.set_quoted('PACKAGE', 'squashfuse')
conf.set_quoted('PACKAGE_NAME', 'squashfuse')
conf.set_quoted('PACKAGE_STRING', 'squashfuse 0.6.2')
conf.set_quoted('PACKAGE_TARNAME', 'squashfuse')
conf.set_quoted('PACKAGE_VERSION', '0.6.2')

# header probes. Only probe headers that come from the toolchain/libc; the
# compression backends (zstd, zlib) are always linked as subprojects here, so
# their headers are asserted below rather than probed (has_header cannot take
# an internal subproject dependency).
foreach h : [
    ['HAVE_ASM_BYTEORDER_H', 'asm/byteorder.h'],
    ['HAVE_DLFCN_H', 'dlfcn.h'],
    ['HAVE_ENDIAN_H', 'endian.h'],
    ['HAVE_INTTYPES_H', 'inttypes.h'],
    ['HAVE_STDINT_H', 'stdint.h'],
    ['HAVE_STDIO_H', 'stdio.h'],
    ['HAVE_STDLIB_H', 'stdlib.h'],
    ['HAVE_STRINGS_H', 'strings.h'],
    ['HAVE_STRING_H', 'string.h'],
    ['HAVE_SYS_STAT_H', 'sys/stat.h'],
    ['HAVE_SYS_SYSMACROS_H', 'sys/sysmacros.h'],
    ['HAVE_SYS_TYPES_H', 'sys/types.h'],
    ['HAVE_UNISTD_H', 'unistd.h'],
    ['HAVE_WCHAR_H', 'wchar.h'],
]
    if cc.has_header(h[1])
        conf.set(h[0], 1)
    endif
endforeach

# zstd and zlib backends are always linked (see dependencies below).
conf.set('HAVE_ZSTD_H', 1)
conf.set('HAVE_ZLIB_H', 1)

conf.set('STDC_HEADERS', 1)
conf.set('HAVE_LIBPTHREAD', 1)
# If <linux/types.h> defines the bit-endian typedefs (__le16/__le32/__le64),
# squashfs_fs.h must use them rather than defining its own, otherwise a
# consumer TU that also pulls in <linux/types.h> (e.g. via <sys/mount.h>) gets
# a conflicting typedef. has_header_symbol does not see typedefs, so probe by
# compiling a use of the type.
if cc.compiles('#include <linux/types.h>\nint main(void){__le16 x=0;(void)x;return 0;}',
               name: '__le16 in linux/types.h')
    conf.set('HAVE_LINUX_TYPES_LE16', 1)
endif
# _FILE_OFFSET_BITS=64 for large-file support
conf.set('_FILE_OFFSET_BITS', 64)

# The low-level FUSE symbol/type facts. fuse3 is an internal (overridden)
# subproject dependency, so its headers cannot be probed with
# has_header_symbol; these values are hard-set for the vendored fuse 3.x.
conf.set('HAVE_DECL_FUSE_ADD_DIRENTRY', 1)
conf.set('HAVE_DECL_FUSE_ADD_DIRENT', 1)
conf.set('HAVE_DECL_FUSE_CMDLINE_HELP', 1)
conf.set('HAVE_DECL_FUSE_DAEMONIZE', 1)
# fuse3 removed the channel API
conf.set('HAVE_DECL_FUSE_SESSION_REMOVE_CHAN', 0)
# fuse3 ll forget op takes uint64_t
conf.set('HAVE_FUSE_LL_FORGET_OP_64T', 1)

config_h = configure_file(output: 'config.h', configuration: conf)

# config.h is generated into the subproject build directory; consumers that
# include squashfuse headers (which pull in common.h -> config.h) need it.
#
# There is a name collision hazard: other subprojects (e.g. libarchive) also
# generate a build-dir "config.h", and all of these build dirs end up on the
# parent target's -I search path. squashfuse's common.h does `#include
# "config.h"`, which - because config.h does not sit next to common.h in the
# source tree - is resolved from the -I search path, and may pick up the wrong
# subproject's config.h. To make the squashfuse macros (notably
# HAVE_LINUX_TYPES_LE16, which decides whether squashfs_fs.h defines its own
# __le* typedefs) authoritative regardless of that ordering, force-include
# squashfuse's own config.h by absolute path before anything else.
config_h_path = meson.current_build_dir() / 'config.h'
config_incdir = include_directories('.')

sqfs_sources = [
    # core (libsquashfuse_convenience)
    'swap.c', 'cache.c', 'table.c', 'dir.c', 'file.c', 'fs.c',
    'decompress.c', 'xattr.c', 'hash.c', 'stack.c', 'traverse.c', 'util.c',
    'nonstd-pread.c', 'nonstd-stat.c', 'cache_mt.c',
    # fuse helper (libfuseprivate)
    'fuseprivate.c', 'nonstd-makedev.c', 'nonstd-enoattr.c', 'stat.c',
    # low-level glue (libsquashfuse_ll_convenience)
    'll.c', 'll_inode.c', 'nonstd-daemon.c',
]

# Compile flags every translation unit that touches squashfuse headers needs:
#  - force-include squashfuse's config.h (see the collision note above)
#  - HAVE_CONFIG_H so common.h also tries to include a config.h
#  - FUSE_USE_VERSION before any fuse header (ll.h includes fuse_lowlevel.h)
#  - _FILE_OFFSET_BITS=64 to match config.h's large-file setting
sqfs_pub_args = ['-include', config_h_path,
                 '-DHAVE_CONFIG_H', '-DFUSE_USE_VERSION=32',
                 '-D_FILE_OFFSET_BITS=64']

libsquashfuse_ll = static_library('squashfuse_ll',
    sqfs_sources, swap_inc, config_h,
    c_args: sqfs_pub_args,
    include_directories: config_incdir,
    dependencies: [fuse_dep, zstd_dep, zlib_dep])

# Propagate the include path, the forced config.h and the public compile args
# so consumers (e.g. src/uenv/rootless.cpp) that #include <ll.h> get the same
# consistent view the library was built with.
libsquashfuse_ll_dep = declare_dependency(
    link_with: libsquashfuse_ll,
    include_directories: config_incdir,
    compile_args: sqfs_pub_args,
    dependencies: [fuse_dep, zstd_dep, zlib_dep])

meson.override_dependency('squashfuse_ll', libsquashfuse_ll_dep)
