> #angular-router

Now we have a bunch of components, but they aren't really hooked up to each other. Let's go ahead and add the angular-router in order to access these components.

We will start by generating a routing module by running: 
`ng generate module app-router --module=app --flat`

The `--module=app` adds the generated module to our `AppModuleComponent` and the `--flat` flag tells the generator not to create a directory for it.

Once we have our module, let's go ahead and add the router to it. Update your `app.router.module` to be:

```
import { NgModule } from '@angular/core';
import { RouterModule, Routes } from '@angular/router';

const routes: Routes = [];

@NgModule({
  imports: [
    RouterModule.forRoot(routes)
  ],
  exports: [
    RouterModule
  ],
  declarations: []
})
export class AppRouterModule { }

```
We are using the routerModule for root and exporting it so that we can provide the components such as the RouterOutlet in all of the components of the app.

Once you run this you will have a router ready to be configured! Notice that right now the Routes array being passed in is empty. We will configure our routes in the next step.