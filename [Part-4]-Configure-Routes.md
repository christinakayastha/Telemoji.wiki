Now that we have a router setup, let's add the routes for our pages. Open up your `./app-router/app-router-routing.module`

Currently we don't have any Routes setup, let's go ahead and add a route for our home component:

```
import { HomeComponent } from '../home/home.component';

const routes: Routes = [
  { path: 'home', component: HomeComponent }
];
```

Once we do this, we still need to add the router-outlet to our app. So in our `app.component.html` go ahead and replace the boilerplate with: `<router-outlet></router-outlet>` This is where the router will inject the route content.

Now if you go to `localhost:4200/home` you should see content from the home component!!

Go ahead and add all the other components we created:
```
import { HomeComponent } from '../home/home.component';
import { JoinComponent } from 'src/app/join/join.component';
import { GameComponent } from 'src/app/game/game.component';
import { FinaleComponent } from 'src/app/finale/finale.component';

const routes: Routes = [
  { path: 'home', component: HomeComponent },
  { path: 'join', component: JoinComponent },
  { path: 'game', component: GameComponent },
  { path: 'finale', component: FinaleComponent }
];
```

All of those components should open up when you go the the respective paths in the browser!

## Route Parameters


