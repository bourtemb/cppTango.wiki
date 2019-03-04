# **[DRAFT]**

# Tango C++ library (cppTango) 9.3.3
March 2019

## What's new (since version 9.2.5)?
* cppTango source code repository has been moved from subversion on [Sourceforge.net](https://sourceforge.net/projects/tango-cs/) to git on [GitHub.com](https://github.com/tango-controls/cppTango). The tango-cs subversion repository on SourceForge has been frozen. The tickets from SourceForge have been converted to [GitHub issues](https://github.com/tango-controls/cppTango/issues).
* cppTango now uses CMake as build system. please refer to [INSTALL.md](https://github.com/tango-controls/cppTango/blob/tango-9-lts/INSTALL.md) file to get more details if you want to build and install from the source code.
* Integration tests are now public and built automatically using Travis CI for Linux.
* cppTango is now using appveyor to automatically build the Tango C++ library on Windows, as well as Windows installers for the Tango C++ library for different Windows compilers (from MSVC9 to MSVC15, 32 bits and 64 bits).
* 

## Changes which might have an impact on users
* log4tango is no longer a separate library. It is now part of libtango library. This means that it is no longer required to link Tango C++ programs with liblog4tango. This also means that programs compiled with a previous Tango 9 release of the Tango C++ library will still require log4tango library at execution time until they are recompiled with the newer cppTango version and until their Makefile is updated to no longer link with log4tango library.
* zmq.hpp file has been removed. This adds a dependency to [cppzmq](https://github.com/zeromq/cppzmq).
* tango.h file is now generated during the build process from the tango.idl file. This adds a dependency to [tango-idl](https://github.com/tango-controls/tango-idl) repository. [omniidl](http://omniorb.sourceforge.net/omni42/omniidl.html) is also required to be able to generate tango.h file.
* The include files are now installed under _<install_prefix>_/include/tango instead of _<install_prefix>_/include. You may have to update your Makefiles in order to match this new include install location.
* log4tango include files are now installed under _<install_prefix>_/include/tango/log4tango. You may have to update your Makefiles in order to match this new include install location.
* DeviceAttribute::get_type() no longer returns API_EmptyDeviceAttribute exception when the DeviceAttribute is empty.
  It returns DATA_TYPE_UNKNOWN instead.
   
  **Warning! This change could lead to Segmentation fault** in code doing something like:
```  
    DeviceAttribute da;
    da = device->read_attribute("AnAttributeWithINVALIDQualityFactor");
    cout << "Type = " << Tango::CmdArgTypeName[da.get_type()] << endl;
```
   Please refer to [#510][i-510] for more details.
* 2 consecutive change events having possibly the same attribute value (but different timestamps) might be sent now during the Device Server startup phase. This was necessary to fix a bug where a client would possibly miss some important change events after a device server restart. Please refer to [#359](i-359) and [#503](pr-503) to get more details.

## Bug fixes
* 

## Feedback
* You can report issues on https://github.com/tango-controls/cppTango/issues or https://github.com/tango-controls/TangoTickets/issues for problems which may affect several repositories or when you don't know where to create the issue (well, now, you know!).

## Contributions
* Contributions are welcome. Please do not hesitate to [create new Pull requests](https://help.github.com/en/articles/creating-a-pull-request) in [cppTango GitHub repository](https://github.com/tango-controls/cppTango).

## Acknowledgement
* 

[i-359]: https://github.com/tango-controls/cppTango/issues/359
[pr-503]: https://github.com/tango-controls/cppTango/pull/503
[i-510]: https://github.com/tango-controls/cppTango/issues/510