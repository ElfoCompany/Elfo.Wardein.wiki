The installation is quite simple. The only step required is to copy/paste the distribution folder into the machine/server to be monitored.

In order to create the distribution folder, clone the GitHub repository on your computer, build it and execute this command in a cmd instance.

```cmd
> dotnet publish -r win10-x64 --output bin/dist/win
```

Of course the cmd must point to the Elfo.Wardein solution folder.

The distribution folder will be created here: 

> C:\Users\mirko.bellabarba\source\repos\Elfo.Wardein\Elfo.Wardein\bin\dist\win

Copy/Paste the content of this folder anywhere you need to install Elfo.Wardein.
