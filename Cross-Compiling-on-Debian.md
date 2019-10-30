Per: https://github.com/Microsoft/vscode/wiki/Cross-Compiling-for-Debian-Based-Linux

`sudo chroot rootfs apt-get install -y libx11-dev libxkbfile-dev libsecret-1-dev`

`export CFLAGS=--sysroot=./rootfs`

`export LDFLAGS=--sysroot=./rootfs`

