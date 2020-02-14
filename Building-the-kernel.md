Building the kernel should generally follow [the KISS guide](https://k1ss.org/pages/install#the-kernel).

The only difference is you'll have to use GNU make, GNU as (both of them are packaged in `gnu` repo directory), and manually specify HOSTCC, CC, and YACC.

You also need to [download a patch](https://lkml.org/lkml/diff/2019/10/29/702/1) that would make it work with byacc instead of bison. (Thanks to E5ten for this)

```sh
/path/to/kernelsource $ wget -O byacc.patch https://lkml.org/lkml/diff/2019/10/29/702/1
/path/to/kernelsource $ patch -p1 < byacc.patch
```
To use `gmake menuconfig`, you may also need `netbsd-curses` (or `ncurses` for its GNU counterpart).

The command to be invoked should generally be like this:

`gmake HOSTCC=cc CC=cc YACC=yacc -j "$(nproc)"`