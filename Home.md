Welcome to the ModularCM wiki!

# What is ModularCM?

ModularCM is a minimalistic, terminal-based, expandable package-based Cell Machine remake.

## Huh?

Ok so basically it is a complete recreation of Cell Machine from the ground up that adds basically nothing extra, but where you can add packages to add stuff for you. It also has no GUI out of the box, so you will use a CLI.

# How do I install ModularCM?

## Some requirements

There are some things required.
You have to install Lua or LuaJIT.

## Downloading source

You click `<> Code`, then click on the green button with `Code` on it, download ZIP.
After you download the zip, you extract it. Then, you have the game. You can just run `main.lua`.

## Cloning with Git

If you have `git` installed, you can skip the entire download step with 1 singular command you can run in the terminal.

```
git clone https://github.com/IonutParau/modularcm 'ModularCM'
```

This will put the code for ModularCM in a newly-made `ModularCM` folder.

# How do I add a package?

This depends on the package manager used.
ModularCM comes with Module Package Manager (or ModPM for short), though if you want, you can use another one.
For Module Package Manager there are 2 methods, and there is also a universal one for all package managers.

## Adding from file

You put the file in the folder where the game's `main.lua` file is, then, you simply start the game and, in the game's terminal, you use:
```
mod add <filename>
```
Replace `<filename>` with the name of the file you downloaded.
This will install it from the file.

## Adding with Git

You simply run the game and run
```
mod git <url>
```
Replace `<url>` with the URL to the repository the package is hosted at.
Please note: Not all packages have a Git URL.

### Advantages of using the Git method

Using `mod git` will allow you to use `mod git_update`, which will reinstall all packages installed with git to update them.
This basically allows you to update your packages without downloading new build files or source code.
Please note: `mod git_update` does not reload the packages. You will have to restart the game.

## A universal method

You download the source code, most likely as a ZIP.
Extract it, to get a folder with the actual code.
Then you move it in the `packages` folder of the game.