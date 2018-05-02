> #angular-cli

The Angular CLI is powerful, and with v6, all of the configuration will be done in the `angular.json` file. Go ahead and open it now.

We will want to use the cli in order to generate components, services and modules (etc). 

Let's go ahead and test this out by running: `ng generate component temp`. 

This will generate the following files:

For the purposes of this demo, we want to use scss and make sure that we are not generating the spec files. To do this you can just update your `angular.json` file. Add this:

```
"schematics": {
        "@schematics/angular:component": {
          "spec": false,
          "styleext": "scss"
        },
        "@schematics/angular:service": {
          "spec": false
        },
        "@schematics/angular:class": {
          "spec": false
        },
        "@schematics/angular:directive": {
          "spec": false
        },
        "@schematics/angular:module": {
          "spec": false
        },
        "@schematics/angular:pipe": {
          "spec": false
        }
      }
```

This will disable the spec file from being added when using any of these schematics. You can also configure other parameters of the schematic generation if you need from here.

We are still waiting on the documentation, but for now you can checkout the `schema.json` of the angular-cli to see what the other options are [here](https://github.com/angular/angular-cli/blob/062faaaa7dbdf949c2ed66fe4070599b14f30afd/packages/%40angular/cli/lib/config/schema.json)

Ok we are all set to start generating our components!!