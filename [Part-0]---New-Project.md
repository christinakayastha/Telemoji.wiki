> #angular-cli

## Dev environment
Make sure that your dev environment is setup for angular (angular cli should be installed). This is the version that we will be working with today:

```
Angular CLI: 6.0.0-rc.9
Node: 10.0.0
OS: linux x64
Angular: 6.0.0-rc.6
... animations, common, compiler, compiler-cli, core, forms
... http, language-service, platform-browser
... platform-browser-dynamic, router

Package                           Version
-----------------------------------------------------------
@angular-devkit/architect         0.5.12
@angular-devkit/build-angular     0.5.12
@angular-devkit/build-optimizer   0.5.12
@angular-devkit/core              0.5.12
@angular-devkit/schematics        0.5.12
@angular/cli                      6.0.0-rc.9
@ngtools/webpack                  6.0.0-rc.10
@schematics/angular               0.5.12
@schematics/update                0.5.12
rxjs                              6.0.0
typescript                        2.7.2
webpack                           4.6.0
```

Note that I'm using a bunch of release candidates, so once v6 comes out, most of this tutorial shouldn't need to change

## New Project

Run: `ng new Telemoji` to create a new project. 

It's that easy to get started! If you open up your `src` directory you will see the `app.module.ts` where our `AppComponent` is bootstrapped.

Awesome, we are ready to go!

## Start the project

Go ahead and run `npm start` to start the project and you should see the default content running in your browser (:
