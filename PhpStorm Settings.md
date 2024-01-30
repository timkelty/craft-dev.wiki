# PhpStorm Settings

## `PHP -> Composer`

- uncheck `Add packages as libraries` 

![php-composer.png](assets%2Fphp-composer.png)

## `PHP -> Debug`

- remove `9000` from `Xdebug -> Debug port` (optional)
  - 9000 is no longer the default port for Xdebug and often conflicts with other services.
- uncheck `Force break at first line when no path mapping specified` (optional)
- uncheck `Force break at first line when a script is outside the project` (optional)

![php-debug.png](assets%2Fphp-debug.png)

## `PHP -> Servers -> Path Mappings`

- For your _additional_ project roots (i.e. composer packages):
  - Absolute path on the server: `/tmp/packages/<package-name>`, e.g. `/tmp/packages/craft-4`

![php-servers-default.png](assets%2Fphp-servers-default.png)
![php-servers-bref.png](assets%2Fphp-servers-bref.png)

## `PHP -> Directories`

- Ensure `vendor` is marked as `Excluded` for each of your _additional_ project roots (i.e. composer packages).

![directories.png](assets%2Fdirectories.png)

## `Languages & Frameworks -> JavaScript -> Libraries`

- Add an entry and include the root of each of your _additional_ project roots (i.e. composer packages).

![javascript-libraries.png](assets%2Fjavascript-libraries.png)

## `PHP -> Include Path`

- Ensure this is **empty**. If not, remove all entries.

![php.png](assets%2Fphp.png)
