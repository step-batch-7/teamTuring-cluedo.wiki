# Contributing guidelines

Welcome Contributors.\
We request you to read all guidelines before contributing.

## Table of Contents

* [Prerequisites](#Prerequisites)
* [Project Skeleton](#Project-Skeleton)
* [Setup for development](#Setup-for-development)
* [Contribution](#Contribution)

<h4 id="Prerequisites"> Prerequisites </h4>

> _You just need to be aware of using below things._

* Node
* ExpressJs
* Mocha
* Supertest

<h4 id="Project-Skeleton"> Project Skeleton </h4>

> _Please follow this project skeleton._

```
Cluedo/
├── .eslintrc.json
├── .gitignore
├── README.md
├── bin
│   └── setup.sh*
├── data\
├── handlers\
├── lib\
├── package-lock.json
├── package.json
├── public
│   ├── css\
│   ├── images
│   │   ├── cards\
│   │   ├── dice\
│   │   ├── gameBoard.png
│   │   ├── playersCharacterFaces\
│   │   ├── startingTile.jpg
│   │   ├── teamTuringLogo.png
│   │   └── tile.jpg
│   ├── index.html
│   └── javascript\
├── server.js
└── test\
```

<h4 id="Setup-for-development"> Setup for development </h4>

> _To contribute for this project you need to do the following things._

 1. clone the repository
  ```
  $ git clone https://github.com/step-batch-7/teamTuring-cluedo.git
  ```
 2. Run executable file from your project root directory
  ```bash
  $ sh bin/setup.sh
  ```

<h4 id="Contribution"> Contribution </h4>

After preparing development environment , select an issue that you want to work on.\
Get the information about that issue form BA.\
make sure you got full clarity about the issue and then assign it to yourself.\
As a pair follow ` TDD ` write tests to cover every line of code you added.
