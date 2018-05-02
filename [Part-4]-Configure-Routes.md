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
import { HomeComponent } from './home/home.component';
import { JoinComponent } from './join/join.component';
import { GameComponent } from './game/game.component';
import { FinaleComponent } from './finale/finale.component';

const routes: Routes = [
  { path: 'home', component: HomeComponent },
  { path: 'join', component: JoinComponent },
  { path: 'game', component: GameComponent },
  { path: 'finale', component: FinaleComponent }
];
```

All of those components should open up when you go the the respective paths in the browser!

## Redirecting Routes
We want to redirect anyone coming to the base route or an unknown to home, we can do this by adding:
```
  { path: '', redirectTo: '/home', pathMatch: 'full' },
  { path: '**', redirectTo: '/home' },
```

## Route Parameters
Sometimes it is useful to pass in additional parameter information through the router. For example, when joining the game, if the user already has a gameId then it would be useful if they could go to that link directly. Let's go ahead and implement this with parameters. Update the following:
```
  { path: 'join', component: JoinComponent },
  { path: 'join/:gameId', component: JoinComponent },
  { path: 'game/:gameId', component: GameComponent },
  { path: 'game/:gameId/:playerId', component: GameComponent },
  { path: 'finale/:gameId', component: FinaleComponent },
```

We can access this in the component using `ActivatedRoute`. For each of these components go ahead and import ActivatedRoute, inject it through your constructor and then use `route.snapshot.paramMap.get('gameId')` to get the respective parameter values.

For example, the join component could look like:

```
import { Component, OnInit } from '@angular/core';
import { ActivatedRoute } from '@angular/router';

@Component({
  selector: 'app-join',
  templateUrl: './join.component.html',
  styleUrls: ['./join.component.scss']
})
export class JoinComponent implements OnInit {
  public gameId;

  constructor(private route: ActivatedRoute) { }

  ngOnInit() {
    this.gameId = this.route.snapshot.paramMap.get('gameId');
  }

}
```
You can log this or add it to the .html file to see it in the browser! This will get a snapshot of the route when the component is loaded. This works fine for us since we don't need to listen to changes on the route, but if we did you can subscribe to the `route.params` observable.

Once you have this you have successfully configured all of your routes and are ready to add content to the pages!