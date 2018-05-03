We have our basic pages setup and now it's time to add some content. In order to build content quickly, we will be using the Angular Material library of components! Let's go ahead and add that to our project.

With Angular v6 schematics it's now really easy to add new dependencies like this. All we have to run is:
```
ng add @angular/material@next
```
Like I mentioned earlier, I'm on the release candidate so we need the @next to get v6. In a few weeks this won't be necessary anymore! :fire: 

Once your run this command you will see:
```
UPDATE package.json (1463 bytes)
UPDATE angular.json (4580 bytes)
UPDATE src/app/app.module.ts (804 bytes)
UPDATE src/index.html (472 bytes)
UPDATE node_modules/@angular/material/prebuilt-themes/indigo-pink.css (56101 bytes)
```
This is saying that these files were updated with the angularMaterial setup. You'll notice that other than adding the dependency, it has also added Material to the app module and imported the necessary fonts. It's picked a prebuilt theme which we are fine using right now.

You will also need to add the cdk by running `ng add @angular/cdk@next`

And that's it! Now you are ready to start importing material components and using them in the app :D