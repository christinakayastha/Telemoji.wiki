Now that all of our material components and buttons are setup, let's go ahead and hook together navigation with router links.

For example, to navigate to the `/join` page:
You can add a router link in the html with: `[routerLink]="'/join'"`
You can add a router navigation pragmatically with: `this.router.navigateByUrl(`/join`);`

Go ahead and add links for all of our buttons. (Pretend that adding Players and creating New games will be implemented later)