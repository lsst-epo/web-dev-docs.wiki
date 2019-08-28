All of the following project level dependencies are Node packages (modules). This belays the fact that all current development is frontend-focussed. There are three main categories: packages useful in your IDE, packages useful in development (not included in website/app build), packages useful in production (included in website/app build).

## In the IDE
Typically these packages will be installed globally `npm install --global PACKAGE-NAME`.  

This is one case where npm does a better job than yarn out of the box.  You can install packages globally using yarn but it does require some understanding of your file system and permissions, and even with that understanding the memory to remember what that understanding was. npm seems to get it right the first time every time for global installs, so probably just use that. Why not? 

See what node packages you have installed globally: `npm list -g --depth 0`

### editorconfig

### prettier

### eslint

### stylelint



## In Development

### webpack

## browserslist

### babel

### eslint

### prettier

### postcss

### autoprefixer

### stylelint



## In Production

### lodash

### axios

### local-storage

### react

### d3







**Install:** `/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

**Update:** `brew update`

**Get a Package:** `brew install PACKAGE-NAME`

**Update a Package:** `brew upgrade PACKAGE-NAME`

**List Packages Installed with Homebrew:** `brew list`

**What's wrong with Homebrew:** `brew doctor`
