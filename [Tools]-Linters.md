We use the following tools to ensure needed code quality and smoothing of the processes:

## [Branchlint](https://www.npmjs.com/package/branch-name-lint/v/1.0.0)
- [Settings](../blob/main/.branchlintrc.json)
- Purpose - ensure proper names for the git branches. Possible prefixes:
* task - working branches, from which the project will be deployed to gt-hub pages
* hotfix - branches for quick fixes
* setup - branches for setting up the project
Examples of valid branches: `task/01-about`, `setup/02-eslint`

## [Editorconfig](https://editorconfig.org/)
- [Settings](../blob/main/.editorconfig)
- Purpose - ensure the same code settings for all editors: end of the line (lf), indentation (2 spaces), ...

## [Eslint](https://eslint.org/)
- [Settings](../blob/main/.eslintrc.json)
- Purpose - ensure the same code quality for js(x) and ts(x) files. All settings splitted into separate files in the folder [./eslint](../tree/main/.eslint)

## [Lintstaged](https://www.npmjs.com/package/lint-staged)
- [Settings](../blob/main/.lintstagedrc.js)
- Purpose - check all changed files, which are going to be committed by eslint and stylelint

## [Nvmrc](https://davidwalsh.name/nvmrc)
- [Settings](../blob/main/.nvmrc)
- Purpose - fix the node version on the project

## [Pretier](https://prettier.io/)
- [Settings](../blob/main/.prettierrc)
- Purpose - ensure the same visual appearance of the code

## [Stylelint](https://stylelint.io/)
- [Settings](../blob/main/.stylelintrc)
- Purpose - ensure the same code quality for files of the styles