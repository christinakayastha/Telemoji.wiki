Now that we have our app mostly setup, let's hook in some data! Remember when we created components earlier, we just pretended to have data on the players etc. and copy-pasted that into several components. If we wanted to have that data for 'real' we would need to pass it up/down the component tree with inputs and outputs. You can imagine that for large component trees this can get messy. Instead what we are going to do is use redux!

First, add redux by running `npm install --save @angular-redux/store` (you will also need to run: `npm install --save rxjs-compat` and might need to fix some t.ds...)

Once we have redux, start by creating a store.ts file and define the IAppState, INITIAL_STATE and rootReducer. Let's also go ahead and create an app.action.ts so that we can set values in the state.

Next in the app.module, configure the store in the constructor.

:tada: done! Now all we have to do is fetch information from the store. We can do this with the `@select` decorator that ng-redux provides. Use this to replace the hardcoded data in game.component and finale.component