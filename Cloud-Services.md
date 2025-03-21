## Current

### Google Cloud Platform

Rubin Observatory at large, and EPO in-particular has chosen [Google Cloud Platform](https://cloud.google.com/) (GCP) as its cloud provider for hosting, infrastructure, and maintenance needs. Unless you are the EPO technical lead or a backend developer your use of the Google Cloud Console will be likely limited to checking logs and the various dashboards that have been created to facilitate development and deployment.

We have four Google Cloud projects:
* Our `development` environment
* Our `integration` environment
* Our `production` environment
* Our DNS project

All of our domains are hosted and managed by either Cloud Domains in GCP or Squarespace.

### Canto

[Canto](https://www.canto.com/) is a Digital Assets Management system (DAM) that our team uses to house an archive of all of the assets (photos, videos, 3D renderings, etc.) the Rubin project produces, and also as a distribution source for all of the media assets we include in our web products.  It has miriad tools for managing, editing, transforming, and sharing assets in the browser.  It features a number of [integrations](https://www.canto.com/integrations/) as well as [a robust API](https://api.canto.com/) and all of the assets are served over a CDN.

We have contracted out NY Studio to develop [a Craft CMS plugin](https://github.com/lsst-epo/canto-dam-assets) that integrates Canto with Craft. The plugin allows content creators to select assets from Canto for embedding in press release, page, and other content intended for a public audience. Canto's webhooks allow for Craft to stay up-to-date with metadata changes after the assets have been added to Craft. 

### User Analytics

[Plausible](https://plausible.io/) is a privacy-friendly analytics service used in our Main Site and Formal Education Investigations. 

## Legacy

These are services we still rely upon but are in the process of shifting away from, or in the process of deprecating those web products that rely upon them.

### Netlify

[Netlify](https://www.netlify.com/) is a static site hosting platform with next.js and gatsby projects in mind. Migrating content from Netlify to Craft CMS is a high priority for the EPO developer group.
