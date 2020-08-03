Building the kernel should generally follow [the KISS guide](https://k1ss.org/install).

The only difference is you'll have to use GNU make, GNU as (both of them are packaged in `gnu` repo directory), and manually specify HOSTCC, CC, and YACC.

You also need to [download a patch](https://lkml.org/lkml/diff/2020/1/30/410/1) that would make it work with byacc instead of bison. (Thanks to E5ten for this)

```sh
/path/to/kernelsource $ wget -O byacc.patch https://lkml.org/lkml/diff/2019/10/29/702/1
/path/to/kernelsource $ patch -p1 < byacc.patch
```
To use `gmake menuconfig`, you may also need `netbsd-curses` (or `ncurses` for its GNU counterpart).

The command to be invoked should generally be like this:

`gmake HOSTCC=cc CC=cc YACC=yacc LLVM=1 -j "$(nproc)"`

## Note since Kernel 5.8

A change in objtool [(since this commit)](https://git.kernel.org/pub/scm/linux/kernel/git/sfr/linux.git/commit/tools/objtool?id=28fe1d7bf89f8ed5be70b98a33932dbaf99345dd) made it impossible to build with `libelf` from `elftoolchain`, as elfutils can't work with Clang, you will need to disable both `CONFIG_UNWINDER_ORC` and `CONFIG_STACK_VALIDATION`. And use either `CONFIG_UNWINDER_FRAME_POINTER` or `CONFIG_UNWINDER_GUESS`. Be advised that using `CONFIG_UNWINDER_FRAME_POINTER` might [degrade the kernel's overall performance by roughly 5-10%.](https://cateee.net/lkddb/web-lkddb/UNWINDER_FRAME_POINTER.html), while `CONFIG_UNWINDER_GUESS` is [prone to false positives](https://cateee.net/lkddb/web-lkddb/UNWINDER_GUESS.html).