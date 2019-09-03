## Introduction
The investigations explore Astronomy 101 topics through an interactive question-answer format using LSST data. The investigations are currently being built as static-sites that rely on locally loaded precursor data (NOT LSST data). This section describes the current investigation work flow and stack.

## Work Flow
Developers collaborate with designers and members of the Education Team to design, build, and test the investigations. Educational materials (Teacher's guides, notebooks, and links to supplemental documentation) can be found in the GOAT Google Doc. Developers and designers work from these materials (and directly with other team members) to create the investigation web apps. 

Currently the apps are:
* Consuming precursor data as JSON
* Designed in [Sketch](https://www.sketch.com/)
* Coded in ES6 Javascript, [React](https://reactjs.org/docs/getting-started.html), SCSS, and HTML
* Built using [Webpack 6](https://webpack.js.org/)
* Deployed as a static site to Github Pages (for production) and [Netlify](https://www.netlify.com/)(for staging)

## The Stack
### Data
The investigation app consumes JSON for precursor astronomical data:
* [[Example data format|stellar-data-format]]
* [[Example local http request|local-http-request]] using [Axios](https://github.com/axios/axios)


