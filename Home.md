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

# Common error messages

## Missing Authentication Token

```
main Q:Reg/w0  : omawslogs.c: omawslogs: createWrkrInstance
main Q:Reg/w0  : omawslogs.c: omawslogs: program error, aws_logs_ensure returned 1 with msg 'Error querying for group rsyslog: Missing Authentication Token'
```

In this case the AWS client does not use any or not the correct credentials.
On EC2 ensure the instance has the right instance profile to grant access to CloudWatch Logs.
On any other system ensure you have the right account credentials configured in `$HOME/.aws`, and/or set the correct environment variables like `AWS_PROFILE`.

## undefined symbol: _ZTIN3Aws35AmazonSerializableWebServiceRequestE

```
main thread    : modules.c: loading module '/usr/lib/rsyslog/omawslogs.so'
main thread    : errmsg.c: Called LogMsg, msg: could not load module '/usr/lib/rsyslog/omawslogs', errors: trying to load module /usr/lib/rsyslog/omawslogs.so: /usr/local/lib/librsyslog_awslogs.so: undefined symbol: _ZTIN3Aws35AmazonSerializableWebServiceRequestE
main thread    : operatingstate.c: osf: MSG could not load module '/usr/lib/rsyslog/omawslogs', errors: trying to load module /usr/lib/rsyslog/omawslogs.so: /usr/local/lib/librsyslog_awslogs.so: undefined symbol: _ZTIN3Aws35AmazonSerializableWebServiceRequestE: rsyslogd: could not load module '/usr/lib/rsyslog/omawslogs', errors: trying to load module /usr/lib/rsyslog/omawslogs.so: /usr/local/lib/librsyslog_awslogs.so: undefined symbol: _ZTIN3Aws35AmazonSerializableWebServiceRequestE [v8.41.0.master try https://www.rsyslog.com/e/2066 ]
```

This happens when librsyslog_awslogs.so is a "Debug" build, but the used aws-sdk-cpp is a "Release" build. In this case some debug symbols are required, but not provided by the SDK.

With problems like these it is always useful to verify the libraries with with `ldd -d /usr/lib/rsyslog/omawslogs.so`.
This will always show an `undefined symbol: Debug` (it does for all rsyslog modules), but any additional undefined symbol indicates an error.

