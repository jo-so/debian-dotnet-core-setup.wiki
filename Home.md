# Welcome to the packaging of dotnet-core for Debian

## Repos

* [debian-dotnet-coreclr](https://github.com/jo-so/debian-dotnet-coreclr) for https://github.com/dotnet/coreclr
* [debian-dotnet-corefx](https://github.com/jo-so/debian-dotnet-corefx) for https://github.com/dotnet/corefx
* [debian-dotnet-core-setup](https://github.com/jo-so/debian-dotnet-core-setup) for https://github.com/dotnet/core-setup
* [debian-dotnet-buildtools](https://github.com/jo-so/debian-dotnet-buildtools) for https://github.com/dotnet/buildtools
* [debian-dotnet-bootstrap-deps](https://github.com/jo-so/debian-dotnet-bootstrap-deps) containing all files from the official tarball I couldn't build from scratch.

## How to build

    % apt-get install cmake clang-3.9 
    % for i in coreclr corefx core-setup buildtools bootstrap-deps; do git clone https://github.com/jo-so/debian-dotnet-$i; done
    % for i in buildtools bootstrap-deps coreclr corefx; do (cd debian-dotnet-$i && dpkg-buildpackage -b); done
    % sudo dpkg -i dotnet-*.deb
    % (cd debian-dotnet-core-setup && dpkg-buildpackage -b)
