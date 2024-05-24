Use composable-functions with a custom parser

There are two approaches to use composable-functions with a custom parser:

- Create an adapter function that will receive a schema and return a schema in the shape of a `ParserSchena`. Example: [the adapt function](https://github.com/seasonedcc/composable-functions/blob/main/examples/arktype/src/adapters.ts).
- Create your custom `withSchema` and `applySchema` that will validate your input and environment and return a `Result`. Example: [the withArkSchema and applyArkSchema functions](https://github.com/seasonedcc/composable-functions/blob/main/examples/arktype/src/adapters.ts).

Check out the [`examples/arktype/src`](https://github.com/seasonedcc/composable-functions/blob/main/examples/arktype/src) directory to understand how we implemented both approaches with [arktype](https://github.com/arktypeio/arktype).