> #angular-material

Now that we have Angular Material all setup, let's go ahead and fill out the components of the app!

## Consolidating Angular Material imports
The first thing that we need to do is to import the modules into the main `app.module`. Because we will be importing a lot of modules, we can create a special `material.module` that does all of the importing for us (so that our app.module is not polluted)

Go ahead and run: 
```ng generate module app-material --module=app --flat``` 
This will generate `material.module` in the current directory and import it into our main appModule

In that file go ahead and import + export the `MatButtonModule`. Then in our `home.component.html` add `<button mat-raised-button color="primary">New Game</button>`. When you open up the home page you should have a material button!

## Adding in basic functionality
Let's go ahead and add all of functionality needed to get the app working. (Don't worry, we will want to edit styles and themes later on!) For now go ahead and add the following to each of the components:
* app.component
  * Toolbar - the header that shows up no matter what page you are on
    * The toolbar should have a menu with links to login/out, and settings
* home.component
  * New Game Button
  * Join Game Button
* join.component
  * GameId Text Input
  * Name Text Input
  * Emoji Text Input
  * Join Button
* game.component
  * Share link
  * Players List
* results.component
  * Tabs for each of the players results
  * List for messages

You can use the mockups _here_ for reference. 

If you are stuck go ahead and checkout the branch in order to get all of these components, but play around with all of the components that Material offers!

## Notes
* Main docs here: https://material.angular.io/components/categories
* I found that not all the modules are listed in the docs (eg ripple) but they are documented from here: https://github.com/angular/material2