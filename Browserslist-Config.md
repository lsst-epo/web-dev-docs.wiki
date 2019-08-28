[BrowsersList](https://github.com/browserslist/browserslist) is a newer pattern with a good head on its shoulders.  It is a config that describes a project's target browser compatibility, and aims to be a single source of truth for a whole host of front-end tools (like babel, stylelint, autoprefixer, etc.).  This config lives in the root of your project and is named `.browserslistrc`.

This config targets browsers used by more than 0.25% of the world, and are still actively maintained (have official support and have had a new version release int eh last 2 years)

```
> 0.25%
not dead
```