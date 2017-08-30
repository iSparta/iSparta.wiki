## macOS 10.9\~10.11 support
From 2.1 we update to libwebp 0.6.0, which has only 10.12 precompiled build. For 10.9\~10.11 user, go to download [ver0.5.2](https://storage.googleapis.com/downloads.webmproject.org/releases/webp/libwebp-0.5.2-mac-10.9.tar.gz) and put `bin/cwebp` and `bin/webpmux` files into `/Applications/iSparta.app/Contents/Resources/app.nw/app/libs/webp/mac/` to replace the original files.

## Windows WIC support
For some Windows users, especially Windows XP SP3 or Windows 7 users. They may face WebP convertor issue. This is because that libwebp use WIC(Windows Image Component) framework, which was introduced after Windows XP SP3. But sometimes the framework may not work. So, you can choose to download and install WIC from the [Microsft Official Site](https://www.microsoft.com/en-us/download/details.aspx?id=32). Or you can just use the libwebp no-wic version instead. To download it, go to [libwebp-0.6.0-windows-x64](https://storage.googleapis.com/downloads.webmproject.org/releases/webp/libwebp-0.6.0-windows-x64.zip) for x64 or [libwebp-0.6.0-windows-x86](https://storage.googleapis.com/downloads.webmproject.org/releases/webp/libwebp-0.6.0-windows-x86.zip) for x86. After downloaded, unzip the files and put `bin/cwebp.exe` and `bin/webpmux.exe` files into `iSparta/package.nw/app/libs/webp/win64/` or `iSparta/package.nw/app/libs/webp/win32/` to replace the original files.

## Linux support
From 2.1 we support Linux. Currently we only test it on Debian based Linux distribution because the binary cli dependency is eaey to maintain. Because the precompiled binary use the shared library, all you just need to do after download is to install dependency `libpng16`, you can use package manager to install:

```bash
sudo apt-get install libpng16-dev
```

For other distributions, if you faced some binary cli not works. Try to download it from the original source(see the `Thanks` part of readme) or to compile yourself and replace the original binary with them. These binary are placed into `iSparta/app/libs/`