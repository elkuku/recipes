# Symfony Flex recipes

Custom [Symfony Flex](https://symfony.com/doc/current/setup/flex.html) recipes for my packages.

| Package                                                         | What the recipe does                                                                                                                                                                                         |
|-----------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [elkuku/symfony-utils](https://github.com/elkuku/symfony-utils) | Copies the dev, deploy and maintenance scripts (`install`, `start`, `stop`, `deploy`, `maintenance`, `maintenance.php`) into `bin/`; from 0.10 also registers `ElkukuSymfonyUtilsBundle` and adds its config |

The recipe also adds `config/packages/elkuku_symfony_utils.yaml` and `config/routes/elkuku_symfony_utils.yaml` with safe
defaults, see the [symfony-utils readme](https://github.com/elkuku/symfony-utils#bundle). Running it again with `--force`
overwrites them, so check `git diff` afterwards and bring your settings back.

For the maintenance mode, require `bin/maintenance.php` at the top of `public/index.php`, before the autoloader
(see the [symfony-utils readme](https://github.com/elkuku/symfony-utils#maintenance-mode)).

## Usage

Add the endpoint to your project's `composer.json`:

```json
"extra": {
    "symfony": {
        "endpoint": [
            "https://api.github.com/repos/elkuku/recipes/contents/index.json?ref=flex/main",
            "flex://defaults"
        ]
    }
}
```

To get new or changed scripts after updating a package, run its recipe again. Flex skips a recipe that
hasn't changed since it was installed, even with `--force`, so `--reset` is needed too:

```shell
composer recipes:install elkuku/symfony-utils --force --reset
```

## Adding or changing a recipe

Recipes live in `<vendor>/<package>/<version>/` on `main`, in the same format as
[symfony/recipes-contrib](https://github.com/symfony/recipes-contrib).
On every push to `main`, the `Update Flex endpoint` workflow regenerates the endpoint files in the `flex/main` branch.
