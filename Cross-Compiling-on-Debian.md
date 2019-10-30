Per: https://github.com/Microsoft/vscode/wiki/Cross-Compiling-for-Debian-Based-Linux

Use this instead to bring in all required packages
`sudo chroot rootfs apt-get install -y libx11-dev libxkbfile-dev libsecret-1-dev`

These are required for allowing the cross-compiler to properly resolve libc, etc.

`export CFLAGS=--sysroot=./rootfs`

`export LDFLAGS=--sysroot=./rootfs`

