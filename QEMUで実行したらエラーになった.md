以下のエラーが表示されて起動できない
M1 Macでやってるから起きるエラーかも...
```
Could not allocate dynamic translator buffer
```

調べてみると、qemuをビルドしなおす必要があるっぽい。

```
$ brew install ninja pkgconfig glib pixman

$ git clone https://git.qemu.org/git/qemu.git
$ cd qemu
$ git checkout master -b wip/hvf
$ mkdir build
$ cd build
$ ../configure --target-list=aarch64-softmmu,x86_64-softmmu,i386-softmmu --enable-cocoa
$ make -j 8
```

- [参考URL](https://www.sevarg.net/2021/01/09/arm-mac-mini-and-boinc/)
