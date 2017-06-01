Welcome to the CSharpOsu Documentation!

# Directions of use
There are 3 ways to add this library to your project:

1. Use DLL

To use this library you must add a reference to the DLL file in your project (Project -> Add Reference -> Browse) and search for CSharpOsu.dll (can be found in the Debug folder of this project) and add it to your project.

2. Compile the DLL

To compile the DLL just open CsharpOsu.sln and just build the project. You will get your DLL in the debug folder.

3. Nuget

N/A

# Getting started
### osu!Api key
Navigate to [osu!APi](https://osu.ppy.sh/p/api) and get your key from there.
### Start writing code
Open up your C# compiler (suggested: Visual Studio) and type this:
```Csharp
OsuClient osu = new OsuClient("x"); // x = Api key
```
This will be the base for using this library.