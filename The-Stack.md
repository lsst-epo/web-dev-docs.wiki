For content driven projects we use [Craft 4 as a headless CMS](https://craftcms.com/docs/4.x/) on the backend and [Next.js](https://nextjs.org/docs/getting-started) on the frontend.



## Craft 4

### Why Craft?

Craft CMS is what powers our websites and web apps, and it is how our content team creates and manages content such as: press releases, announcements, survey tours, and formal education investigations - to name a few. It is written in PHP and sits on top of the Yii web framework and makes use of a suite of other PHP dependencies that are managed by [Composer](https://getcomposer.org/). Craft can be configured to serve up frontend pages, but we run Craft in headless-mode such that it only serves up data to our React.js/Next.js frontends via a graphQL API and not markup. Its dashboard is fairly intuitive for content creators to use, but is not without its idiosyncrasies - which the developer group has worked around and have attempted alleviate the pain points thereof. 

Craft excels in internationalization via what it refers to as "multi-sites", or put another way: replicated entry structures with translated text that makes switching between languages on the frontend fairly straightforward. This is important to the EPO team and Vera Rubin Observatory as a whole because of the international audience that EPO caters to.

It is notoriously cumbersome to develop plugins for Craft CMS because of its proprietary nature (the documentation is thorough regarding installation and configuration, but not so much for extending functionality) and as such the developer group has contracted out the development of two plugins:

[Canto DAM Assets](https://github.com/lsst-epo/canto-dam-assets) which allows content creators to select Canto assets within the Craft dashboard for an image or gallery field, and also allows for Craft to automatically update when metadata is updated in Canto. The development was done by NY Studios who still mostly provides updates and support, but at times the developer group contributes minor updates.

[Craft Next.js Builds](https://github.com/lsst-epo/craft-next-js-builds) which automates the frontend static revalidation process when a Craft entry is created or updated. The development was done by Cast Iron Coding, but we now have taken ownership over updates and maintenance.

During your day-to-day development you will likely rarely need to dive "under the hood" of the Craft CMS ecosystem, but you will need to know how to install Composer dependencies and bring the Craft container for each app up and down.

### Modeling content in Craft

The GUI in the Craft Admin Dashboard makes declaring and editing new Entry Types and Fields quick and easy.  The state of the structure of the data is maintained in what are known as "project configs" - that is: YAML files that track fields and their names, entry structures, etc.  Project configs are applied when the project is bootstrapped making your work very portable across environments.  Asserting such fine control over such complex things all in a GUI in the dashboard also means devs can get going in Craft quite quickly, not getting bogged down by code/syntactic idiosyncrasies.



### Creating content in Craft

Craft is a fairly unopinionated CMS which lends itself well to both traditional text-heavy web content like pages and posts, as well as defining very customized structured data.  

For the former, as much as possible, we take the composable "Content Block" approach, rather than a "Page Template" approach.  The distinction being that where a "Page Template" approach requires a new "set in stone" page template for every type of page on your site, the composable "Content Block" approach supplies the content creator with a set of building blocks they can select and arrange to "compose" pages.  This approach not only allows for more variance across pages, but also means a block of content can easily be abstracted out of a Page Entry, and into its own Entry, at which point that block of content can be reused across any pages.  For instance, if you have a Callout Content Block, any Callout the content creator creates can just be a one-off for whatever page they're working on, but also every Callout that is created is saved as its own Entry, independent of whatever page it is on, and therefore identical instances of that Callout can then be reused across any page.

For non-page content a Content Block approach usually isn't appropriate, but the wide array of off the shelf fields, and the ability to define highly complex custom fields, means you have a lot of tools at your disposal to create Entries, and create relationships between Entries, such that nearly any shape of data is achievable in the CMS.



## Next.js

React is a fairly freewheeling javascript framework.  [next.js](https://nextjs.org/docs) provides enough structure/framework to keep your repo/project well organized and also dead simple configurations for your builds.  It is a framework optimized for SSR and/or Static content, and/or Dynamic content.  This versatility means it's never a stretch to use Next.js in a project.  Because it's never one way or the other, but as many ways as you'd like, different aspects of a project can be optimized for different use cases.

### Revalidation

To update content after changes in Craft, each Next.js instance has an endpoint called /api/revalidate that accepts a URI from Craft which is then revalidated using [revalidatePath](https://nextjs.org/docs/app/api-reference/functions/revalidatePath)

## graphQL

[graphQL](https://graphql.org/) is a query language that thrusts more than the usual amount of ""API data-fetching" onus to the frontend.  It's not the most flexible way to compose queries, and that's sorta the point.  Each query is sorta a little schema validating what you want, against what you get, against what is available.

### Querying

[urql](https://github.com/urql-graphql/urql) is the preferred GraphQL client and is used across rubin-obs-client, investigations-client, and skyviewer-client.

#### Typed Responses

To generate typings for GraphQL queries, we use [GraphQL Codegen](https://the-guild.dev/graphql/codegen). Each query needs to have it’s types regenerated after a change to either the query or the Craft schema.

#### Legacy

[graphql-request](https://github.com/graffle-js/graffle) is a minimal client that was used by rubin-obs-client and skyviewer-client. It is still used by client-side queries on rubin-obs-client. Replace where possible.

## CSS Modules

[CSS Modules ](https://github.com/css-modules/css-modules)are the preferred styling method for all projects. Why?

* Next.js supports CSS modules out of the box
* Tree shakeable, Next bundles only CSS used by components
* Can integrate SASS and PostCSS
* Compiled at build-time, adding no client overhead and can be used in React Server Components
* Locally scoped to avoid styling conflicts
* Has a very similar API to styled-components
* Use [PostCSS](https://postcss.org/) where necessary to extend functionality of CSS. Less brittle than SASS and many PostCSS features can be progressively removed as CSS standard adds features.

### Legacy

#### [styled-components](https://styled-components.com/) 

used on rubin-obs-client, investigations-client, and epo-react-lib. Powerful styling utility that interfaces easily with React props, avoids className chaining. Why was it dropped?

* Requirement of React Context that limits server component usage
* Increases client bundle size
* Runtime class generation delays paints
* Can cause hydration errors
* Replace where possible in rubin-obs-client and investigations-client

Still favored by epo-react-lib for it’s “run anywhere” abilities.

#### SASS 

used in skyviewer-client, static investigations. All projects have some amount of global SASS baseline. Why was it dropped?

* Brittle builds, breaks easily if paths change
* Style conflicts
* Needs BEM-style naming to avoid collisions
* Larger bundle size, no tree shaking
* Replace where possible in skyviewer-client

## Packages we like

[headlessui](https://headlessui.com/) - suite of components with no styling applied but all the other niceties of functionality and accessibility. Handles a lot of the more finicky web components without having to fight built-in styles. If you're about to make something complex, check if it already exists here.

[every-layout.dev](https://every-layout.dev/) - very helpful toolset of layout primitives. Slowly working on adding these into the library, these layouts can be composed into almost anything and can save a ton of time doing little tweak-y layouts. Ask for the link to the guide we purchased.

[Inclusive Components](https://inclusive-components.design/) - similar to the above but with a focus on accessibility, the bit about cards is one of the most useful pieces in the entire set. Ask for the link to the guide.

[utopia.fyi](https://utopia.fyi/) - fluid font and spacing tokens 