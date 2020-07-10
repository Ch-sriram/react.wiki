Any framework/language keeps on updating every week/month. We can update the packages installed for our particular project (`yarn`/`npm`) using the console.

In the terminal (inside our react project), we'll type in `yarn list [package-name-1] [package-name-2] [package-name-3]....`. Example usage: `yarn list react react-dom react-scripts` and press "Enter". Using `npm`, we simply replace `yarn` with `npm` in the command mentioned before. We should see the following output in our terminal:

<pre>
$ npm list react react-dom react-scripts
monsters-rolodex@0.1.0 C:\Users\srira\Desktop\repos\react\monsters-rolodex
+-- react@16.13.1
+-- react-dom@16.13.1
`-- react-scripts@3.4.1
</pre>

Now, before upgrading our packages from the console, we can look into the **package.json** file, which should look somewhat like the following:

<pre>
{
  "name": "monsters-rolodex",
  "version": "0.1.0",
  "private": true,
  "dependencies": {
    "@testing-library/jest-dom": "^4.2.4",
    "@testing-library/react": "^9.5.0",
    "@testing-library/user-event": "^7.2.1",
    "react": "^16.13.1",
    "react-dom": "^16.13.1",
    "react-scripts": "3.4.1"
  },
  "scripts": {
    "start": "react-scripts start",
    "build": "react-scripts build",
    "test": "react-scripts test",
    "eject": "react-scripts eject"
  },
  "eslintConfig": {
    "extends": "react-app"
  },
  "browserslist": {
    "production": [
      ">0.2%",
      "not dead",
      "not op_mini all"
    ],
    "development": [
      "last 1 chrome version",
      "last 1 firefox version",
      "last 1 safari version"
    ]
  }
}
</pre>

We can see that, in our `"dependencies"` object, we have details about the packages that are installed and being used in our project. The packages installed as the `"dependencies"` have a version number, some with caret (^) symbol in-front of them and some with no caret symbol. 

The caret (^) symbol simply tells the package manager that this particular package/dependency can be updated to the latest stable version of itself automatically whenever we update the packages used inside the project. 

Whereas, some versions don't have the caret (^) symbol and therefore, these are there to say to the package manager that this particular package cannot be update to a newer stable version, even if there is a newer version available for the dependency (this is usually done to avoid any breaking changes between different teams working on the same project, if all use the same version of React, the project can be deployed properly, otherwise, there can be issues with deployment).

Now, if we update our **package.json** and try to run `yarn upgrade`, we will get the following message in our terminal:

<pre>
$ yarn upgrade
yarn upgrade v1.19.1
error Outdated lockfile. Please run 'yarn install` and try again.
info Visit https://yarnpkg.com/en/docs/cli/upgrade for documentation about this command.
</pre>

**NOTE**: This error won't be generated if we use `npm` as our package manager.

Although we have seen an error, it is perfectly fine because all it means is that `yarn upgrade` is not going to work because we change the rules in our **package.json** file when we added the caret(^) in-front of some dependency version and the versioning inside our project is currently locked to the way we had the rules in the **package.json** file previously. And because we changed the rules in **package.json** file, a new **package-lock.json** file now has to be auto-generated after we run `yarn install` in the terminal.

What is **package-lock.json** file?
It is simply an auto-generated file which locks all the versions of the dependencies we use in our project based on the rules that we set inside our **package.json** file. The rules can be the version number, scripts, names, etc in the **package.json** file. The **package-lock.json** file is there so that when a lot of people are working on the same project, the lock file ensures that everyone uses the same versioning to work on the project and everything is consistent.

After we run `yarn install`, we will generate a new lock file and then we can run `yarn upgrade` again, and this time, all the dependencies will be upgraded in our project.

**NOTE:** All of this need not be done if we use `npm` as our package manager. We simply type in `npm update` and everything else will be handled by `npm`.

Now, whenever we upgrade our packages using `yarn` package manager, we might be having some vulnerabilities (which are dependencies needed by other dependencies installed in the project), and to fix those vulnerabilites, we might have to manually install them using `yarn install [package-name]`.

But using `npm` as the package manager, if we have any vulnerabilities in the project, we can simply run `npm audit fix` command in our terminal. It will download and install all the required dependencies needed by other installed dependencies in our project.