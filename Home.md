# Distribution Support

Due to the multiple C libraries and compile options I find it difficult to tell which systems could or should be supported.
I would like to support Ubuntu and Amazon Linux, because I have the impression those are the most widely used distributions on EC2.

## Ubuntu 18.04 :heavy_check_mark:

Successfully tested. -- The `build_and_install.sh` works as is.

## Debian 9 (Stretch) :x:

The `build_and_install.sh` works, but I cannot load the plugin. Error is:
`could not load module '/usr/lib/x86_64-linux-gnu/rsyslog/omawslogs.so', dlopen: /usr/lib/x86_64-linux-gnu/rsyslog/omawslogs.so: undefined symbol: r_dbgprintf`.

I manually rebuild the plugin with `./configure --disable-debug ...`, but the error stayed the same.

## Amazon Linux 2 :x:

Had an error loading the plugin.
