All of the following project level dependencies are Node packages (modules). This belays the fact that all current development is frontend-focussed. There are three main categories: packages useful in your IDE, packages useful in development (not included in website/app build), packages useful in production (included in website/app build).

## In the IDE
Typically these packages will be installed globally `npm install --global PACKAGE-NAME`.  

This is one case where npm does a better job than yarn out of the box.  You can install packages globally using yarn but it does require some understanding of your file system and permissions, and even with that understanding the memory to remember what that understanding was. npm seems to get it right the first time every time for global installs, so probably just use that. Why not? 

See what node packages you have installed globally: `npm list -g --depth 0`

Most of these tools aim to keep a codebase uniform across contributors, as well as organized and legible.  Mostly these tools enforce opinions about the format and structure of the code on the page.

All of the tools in this section can be configured to produce `errors` or `warnings`, and in turn halt builds or commits, or just print infractions and suggestions in the terminal. They can be configured to fix problems automatically. You can also use them in conjunction with IDE plugins in order to view and fix rule infractions in-place. Rules and tools can be disabled inline, or for an entire file.

### editorconfig
[EditorConfig](https://editorconfig.org/) is a code styling tool.  Code styling impacts the basic level of formatting different code (file types) in your IDE.  For instance controlling indentation/spacing. It is not concerned with how you are using the languages corresponding to the designated file types.  This configuration will only have an effect if you add the [corresponding plugin](https://editorconfig.org/#download) to your IDE.

Example [[config|EditorConfig Config]]

### prettier
[Prettier](https://prettier.io/) is an opinionated code formatter that works with many popular languages, including js, jsx, scss, and ruby. For the most part, on our projects, we only use it for js and jsx, and its use is knit into how we use [ESLint](https://eslint.org/): ESlint manages any/all linters that interact with javascript-like files, Prettier included, and Prettier is responsible for the "structure" of those files, while other linters/configs handle how the javascript in those files is implemented.  For instance, we might use prettier to control when and where commas or line breaks are included, but we would use another linter to decide when a variable should be defined using `let` vs `const`. To cleanly achieve this integration, there are [additional configs](https://prettier.io/docs/en/integrating-with-linters.html) that disable rules that conflict with other linters (i.e. it defers to other similar rules configured in other linters). 

Example [[config|Prettier Config]]

### eslint
[ESLint](https://eslint.org/) is a js and jsx linter that helps you to follow ES6/Javascript best practices, adopt popular patterns and adhere to style guidelines. Being such a flexible and loosely-typed language, Javascript is especially prone to developer errors that can not be spotted until you execute the code.  Carefully linting your code can help you avoid some of the more common syntactical errors, and also ensure your code conforms to standards other developers might be familiar with (and hopefully increase legibility). One such standard we rely on is [Airbnb's styleguide](https://github.com/airbnb/javascript).

Example [[config|ESLint Config]]

### stylelint
[StyleLint](https://stylelint.io) is for styles (CSS, SCSS, Sass, or Less) what ESLint is for Javascript.  With it you can enforce rules about general formatting, what properties are allowed, and catch syntactical errors.  For instance we use stylelint to enforce rules about the order properties should be in, how many levels of nesting are allowed, and what formats for colors are allowed (hex vs rgb vs color name).

Example [[config|StyleLint Config]]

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
