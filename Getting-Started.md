## Contents

1. <a href="#pre">Prerequisites</a>
1. <a href="#install">Installation</a>
1. <a href="#hello">&ldquo;Hello World!&rdquo;</a>

<a name="pre" />
## Prerequisites

To use the AppX Generator, you will need to have Git, NodeJS, and NPM installed.

### Git
You can get Git [here](https://git-scm.com/downloads). If you are on Windows, during the installation, make sure you select the second option, which will allow you to run Git from the command prompt:

[[images/git-settings.png]]

### NodeJS and NPM
NodeJS and NPM are available together [here](https://nodejs.org/download/). If you are on Windows, you should restart your computer after installing both Git and NodeJS.

<a name="install" />
## Installation
To install the AppX Generator along with Gulp and Yeoman, open a command prompt/terminal and type:
```shell
npm i -g gulp yo generator-appx
```

<a name="hello" />
## &ldquo;Hello World!&rdquo;

### Create an empty folder

After you have the generator installed, create a new folder. Then `cd` to it using a command prompt/terminal.

You can create a directory through Windows Explorer/Finder or directly from the command line:
```shell
mkdir test
cd test
```

On Windows, if you created the folder using Windows Explorer, you can double click to enter the folder to view its contents. There is a quick shortcut you can do to bring up a command line in the proper directory. Both the command prompt or the Git Bash shell will work. To bring up a command prompt, `shift` + right click in the folder and click `Open command window here`. For Git Bash, just right click and click `Git Bash here...`.

### Yo

The next step is to get the project scaffolded out. To do this, type the following it your command line:
```shell
yo appx
```

You will then receive a few prompts. If this is your first time scaffolding out a project, it is recommended to just accept the defaults. To do so, you can just hit `Enter` to each prompt.

Yeoman will then scaffold out the app for you and proceed to install the npm dependencies. This step will take some time on slower machines because of the npm dependency installation. To easily speed this up significantly check out the [Tips](https://github.com/alxlu/generator-appx/wiki) section in the sidebar.

### Folder Structure

The project will scaffold out the following folder structure.
```
├── README.md
├── gulpfile.js/
│   ├── ...
├── node_modules/
│   ├── ...
├── package.json
└── src/
    ├── AppxManifest.xml
    ├── bundles/
    ├── css/
    ├── html/
    ├── img/
    ├── js/
    └── misc/
```

### Run Gulp

Next, simply type:
```shell
gulp
```
This should begin all the default gulp tasks, create a local server, and spawn your default browser pointing to the local server.

**Note:** If your default browser is Microsoft Edge, this will not work. This is because of a built in security restriction that prevents Microsoft Edge from accessing localhost. You can load up another browser and point it to ```http://localhost:3000```. Or, to get around the localhost restriction, you can follow the instructions [here](http://dev.modern.ie/platform/faq/how-can-i-debug-localhost).

