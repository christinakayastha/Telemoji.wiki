> #angular-material

Now that we have Angular Material all setup, let's go ahead and fill out the components of the app!

## Consolidating Angular Material imports
The first thing that we need to do is to import the modules into the main `app.module`. Because we will be importing a lot of modules, we can create a special `material.module` that does all of the importing for us (so that our app.module is not polluted)

Go ahead and run: `ng generate module app-material --module=app --flat` to generate `material.module` in the current directory and import it into our main appModule

In that file go ahead and import + export the `MatButtonModule`. Then in our `home.component.html` add `<button mat-raised-button color="primary">New Game</button>`. When you open up the home page you should have a material button!