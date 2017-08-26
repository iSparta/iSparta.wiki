## macOS 10.9\~10.11 support
From 2.1 we update to libwebp 0.6.0, which has only 10.12 precompiled build. For 10.9\~10.11 user, go to download [ver0.5.2](https://storage.googleapis.com/downloads.webmproject.org/releases/webp/libwebp-0.5.2-mac-10.9.tar.gz) and place `cwebp` and `webpmux` files into `/Applications/iSparta.app/Contents/Resources/app.nw/app/libs/webp/mac/` to replace the original files.

## Linux support
From 2.1 we support Linux. Currently we only test it on Debian based Linux distribution because the binary cli dependency is eaey to maintain. Because the precompiled binary use the shared library, all you just need to do after download is to install dependency `libpng16`, you can use package manager to install:

```bash
sudo apt-get install libpng16-dev
```

For other distributions, if you faced some binary cli not works. Try to download it from the original source(see the `Thanks` part of readme) or to compile yourself and replace the original binary with them. These binary are placed into `iSparta/app/libs/`