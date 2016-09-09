### Requirements
You need to download and install .NET Core SDK to be able to build the project.

***Windows:***
Download and install [.NET Core](https://go.microsoft.com/fwlink/?LinkID=809109)

***Linux:***
Depend on what distro you are using you need to install .NET Core runtime.

1. [.NET Core Ubuntu 14.04, 16.04 & Linux Mint 17](http://www.microsoft.com/net/core#ubuntu)
2. [.NET Core Debian 8](http://www.microsoft.com/net/core#debian)
3. [.NET Core Fedora 23](http://www.microsoft.com/net/core#fedora)
4. [.NET Core CentOS 7.1 & Oracle Linux 7.1](http://www.microsoft.com/net/core#centos)
5. [.NET Core openSUSE 13.2](http://www.microsoft.com/net/core#opensuse)

***Mac OS X:***
[.NET Core For Mac OS X 10.11](http://www.microsoft.com/net/core#macos)

----

Clone and download the project dependencies like below:

    git clone https://github.com/al1b/KTOP.git
    cd KTOP
    dotnet restore

Build and running the project:

    cd ./src
    cd ./KTOP.CLI
	
    dotnet build
    dotnet run

Publish the project:

    cd ./src
    cd ./KTOP.CLI
	
    dotnet publish
