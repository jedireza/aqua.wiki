The goal of this page is to explain the changes you may need to make in order to deploy your Aqua app to Heroku.


## Dependencies and build files

By default when you deploy to Heroku, it doesn't install `devDependencies`. But our client-side assets need to be compiled. And the compiling is done using some tools we keep in `devDependencies`. There are a few different approaches to get this working:

 - Move all the necessary dependencies from `devDependencies` into `dependencies`.
   - Not great when you like to have a distinct separation between what things are required to run the app vs what things are required during development and to compile the assets.
 - Stop `.gitignore`ing your `/node_modules` and `/public` directories and commit everything to your repo.
   - This is a common practice and can help make your app more resilient to changes in modules you didn't expect or that contain breaking changes your app relies on.
 - Add a Heroku config variable `NPM_CONFIG_PRODUCTION=false` which will signal `npm` to install all dependencies, not just production dependencies.
   - This is kind of a lazy solution that allows us to keep our `devDependencies` separated but does leave us open to changes in other modules. Because Aqua is a boilerplate we chose not to commit dependencies to our repo and leave that decision up to you.

For the live demo of Aqua we chose to go with that latter option. By following these these instructions:
https://devcenter.heroku.com/articles/nodejs-support#customizing-the-build-process

We added a config var: `NPM_CONFIG_PRODUCTION=false`. You can do this via the `heroku` command line client or via the web interface.

Then we added a `postinstall` script to our `package.json` to run `$ gulp build` after all dependencies have been installed.

```js
{
  "name": "getaqua",
  "scripts": {
    // ...
    "postinstall": "gulp build"
  }
  // ...
}
```

If you're committing your compiled assets to your repo, you may not need a `postinstall` script.

## MongoDB instance

For the live demo we used the MongoLab add-on.

```bash
$ heroku addons:add mongolab
```

If you choose a different database provider, just be sure to find the config variable that get's added to your app and update your `/config.js` file.

```js
// ...
var config = {
    // ...
    hapiMongoModels: {
        $filter: 'env',
        production: {
            mongodb: {
                url: process.env.MONGOHQ_URL
            },
            autoIndex: false
        },
        // ...
    },
    // ...
};
// ...
```


## Other configuration changes

You'll need to update your `/config.js` file and let the port be defined by the environment variable Heroku provides. We just need to add the `production` key like so:

```js
// ...
var config = {
    // ...
    port: {
        web: {
            $filter: 'env',
            test: 9000,
            production: process.env.PORT,
            $default: 8000
        }
    },
    // ...
};
// ...
```

You'll also need to change your `/manifest.js` file and remove the `host` key like so:

```js
// ...
var manifest = {
    // ...
    connections: [{
        port: Config.get('/port/web'),
        labels: ['web']
    }],
    // ...
};
// ...
```

_Note: There is an issue with not having a host key defined. See [PR #4](https://github.com/jedireza/aqua/pull/4) for details._


## Use the Force

We hope this was helpful. If you have questions or think this page should be expanded please contribute by opening an issue or updating this page.