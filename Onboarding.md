If these instructions don't help, or you have other concerns, please open an issue and ask.

## Installation
Thanks for taking a look at contributing to Web Story. To set up your development environment:
- Install [Git](https://git-scm.com/downloads) if you don't have it.
- Install [Node JS](https://nodejs.org/en/), which is used in development.
- Install a good IDE. The author prefers [Visual Studio Code](https://code.visualstudio.com/).
- Clone in an empty folder by running `git clone https://github.com/NinthDesertDude/web-story.git`.
- Open a terminal in that folder and run `npm install -g yarn` then `yarn install -pnp` to get node modules.

**Do not run npm install**. If you do, delete node_modules and run yarn install again.

At this point, you should be able to run the program with `yarn run start`. If not, and you suspect an error, please raise an issue for it.

**Ease-of-use instructions for VS Code**
Go to the extensions tab and download both the Prettier and Eslint extensions. Violations of eslint and prettier rules will be seen in real-time. Prettier should run automatically on save. (If it doesn't, press Command+Shift+P and type "format document with", select the option and select "configure default formatter". Set it to Prettier.)
***
## Commands
Here are the commands and what they do.

- `yarn run start`: Opens the browser to localhost:3000, where the app is served with hot module replacement and source mapping.
- `yarn run build`: Creates a production build. You can run `serve -s` to test it on localhost:5000.
- `yarn run lint-code`: Runs eslint on all files.
- `yarn run lint-prettier`: Runs prettier on all files.
- `yarn run test`: Runs all Jest tests.
***
## Contributing
All contributions are made under the [MIT license](https://github.com/NinthDesertDude/web-story/blob/master/LICENSE).

**Localization**  
Localize all strings visible to the user in the app by including entries in LocalizedStrings.ts. Leave unlocalized strings in English. Add new languages under Localization.ts.

**Testing**  
Test for accessibility and write unit/integration tests. Unit tests are very important for complex areas like the expression parser. Integration tests can be written at will. About 70-90% coverage is ideal. Anything less and areas may be missed. Anything more and tests will get rewritten too often.

Write unit tests with [testing-library](https://github.com/testing-library/react-testing-library) for complex features. Do this by making a test file for each file you want to test against, using the same name but the suffix .test.ts or .test.tsx instead, and keep it in the same directory. Check existing test files for an example. There are no coverage requirements in this repo, but please write tests for any complicated logic.

**Best Practices**  
Follow best practices for HTML (e.g. using semantic tags), JS (e.g. avoiding multicasting in redux) and CSS (e.g. using rem and media screen size behaviors).

Please add comments for any tricky or unexpected code, for any bug fix that required investigation, and to mark places where work needs to be done (prefix with `TODO:`). If a workaround is made because there is an issue with an upstream dependency, say so and provide a link to the bug or work item in the upstream dependency. For example, an accessibility issue in the components of the fluentui/react package.
***
## Project Description
This is a single-page application. Git is used for version control.

Developers write code in Typescript and ES6 (a.k.a. ECMAScript 2015) syntax. When starting the project locally, hot module replacement (HMR) monitors for changes to files. When any are detected, Webpack outputs a new chunk so they're immediately visible. When building the project for production, Webpack outputs all assets and the javascript code, chunked out for parallel downloading, to the build folder. These are designed to be statically served (i.e. they require no server).

This project uses Husky to check code style with Prettier and ESlint as part of a pre-commit script that runs as a git hook. You can bypass this check with `--no-verify`, e.g. `git commit -m "some message" --no-verify`, though this is not recommended. For VS Code users, you won't see any info if you use the commit button and a pre-commit check fails. Therefore it's recommended to run git commits with the built-in terminal in VS Code instead.