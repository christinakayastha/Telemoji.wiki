> #angular-router

Now we have a bunch of components, but they aren't really hooked up to each other. Let's go ahead and add the angular-router in order to access these components.

We will start by generating a routing module by running: 
`ng generate module app-router --module=app --routing`

The `--module=app` adds the generated module to our `AppModuleComponent` and the `--routing` flag tells the generator to import the appropriate `RouterModule` components

Once you run this you will have a router ready to be configured! If you look at your `app-router/app-router-routing.module` you will see that the RouterModule is configured but the Routes array being passed in is empty.

We will configure our routes in the next step.