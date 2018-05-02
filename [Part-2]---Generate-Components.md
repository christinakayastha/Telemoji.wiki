> #angular-cli, #schematics

Let's go ahead and generate some components to get our game started. We will need:
* Home - Main screen that the player lands on
* Join - A page to join a game
* Game - The page to show when the player is playing a game
* Finale - The page that shows all the results of the game

We can use the angular component generator schematic to do this for us.

Go ahead and run: `ng generate component home`. This will result in the following message:
```
CREATE src/app/home/home.component.scss (0 bytes)
CREATE src/app/home/home.component.html (23 bytes)
CREATE src/app/home/home.component.ts (262 bytes)
UPDATE src/app/app.module.ts (388 bytes)
```
This is saying which files were created for the component, as well as the ones that were updated. This call will automatically update your `app.module.ts` and add the `HomeComponent` as a `Declaration`!

Run the following commands to generate the rest of the components:
```
ng g c join
ng g c game
ng g c finale
```
*Note: g and c are aliases for `generate` and `component` respectively.

If you want more info about the generate command you can use `ng generate --help`. You can also see the optional params that can be passed into the the generate component command with `ng generate component --help`. Note that we could have set the style extension or spec options here if we didn't modify our `angular.json` earlier.

We have a few components and we're ready to hook them up!
