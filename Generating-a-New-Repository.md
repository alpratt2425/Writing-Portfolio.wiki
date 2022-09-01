## How to generate your repository

We assume you already have [node.js](https://nodejs.org/) installed.

Install `create-openapi-repo` globally:

`npm install -g create-openapi-repo`

or use [`npx`](https://medium.com/@maybekatz/introducing-npx-an-npm-package-runner-55f7d4bd282b):

We'll use `npx` in this example. However, remove `npx` if you installed it globally.

`npx create-openapi-repo`

You will be presented with some questions. You can create a new definition or use an existing definition to initialize your project.

Please note, if you do start a new one, remember to [create a GitHub repo](https://help.github.com/articles/create-a-repo/#create-a-new-repository-on-github) where your OpenAPI definition will live.

If you use the prior version of this generated repository, please read the following upgrade instructions.

**Upgrading from a prior version**

Migrate your repository from a previous structure of OpenAPI repo to this newer structure with our migration tool.

Run this in the root folder of your repo.

`npx create-openapi-repo --migrate-2-3`

Note: the migration tool does not migrate plugins automatically. You would need to manually add them to the `transformers` folder.