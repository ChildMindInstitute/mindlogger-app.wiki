MindLogger is a really large project, so we've split its parts into different repos.

## Stack architecture diagram
[[[/images/stack.png|stack]]](https://github.com/ChildMindInstitute/mindlogger-app/wiki/images/stack.svg)<sup>[*](#vue-to-react)</sup>

<sup name="vue-to-react">*</sup> Our current web app is in Vue, but its React-based replacement is in active development.

## Documentation repos
* https://github.com/ChildMindInstitute/mindlogger-landing
  * this is the landing page for https://mindlogger.org
  * its purpose is to provide quick links to download the app
  * it also links to a researcher focused "about" site
* https://github.com/ChildMindInstitute/mindlogger-website
  * this is the code for the researcher focused "about" site
  * this site isn't meant for users of the app
  * hosted at https://childmindinstitute.github.io/mindlogger-website
* https://github.com/ChildMindInstitute/MATTER-spec-docs/tree/master/active/MindLogger
  * these are the spec-docs for all aspects of the MindLogger project.
  * We use it to keep track of the features we will add in the near future


## Clients
* https://github.com/ChildMindInstitute/mindlogger-app
  * this is the repo for the iOS and Android app
  * this is where this wiki is hosted!
  * written with **react-native**
* https://github.com/ChildMindInstitute/mindlogger-web
  * this is the repo for the web version
  * hosted at https://web.mindlogger.org
  * written with **Vue** and components from https://github.com/ReproNim/schema-ui
* https://github.com/ChildMindInstitute/mindlogger-admin
  * this is the repo for the web version
  * written with **Vue**

## Server
* https://github.com/ChildMindInstitute/mindlogger-app-backend
  * this is the repo for the MindLogger server
  * written in **Python** and using **MongoDB** vie the [Girder](https://github.com/kitware/girder) library
  * dev database is hosted on https://dev.mindlogger.org
  * prod database is hosted on https://api.mindlogger.org

## Bug report

* https://github.com/ChildMindInstitute/MindLogger-bug-reports
  * this is a repo where we keep track of bugs
  * you can add a bug without a github account by going to:  https://gitreports.com/issue/shnizzedy/MindLogger-bug-reports

## Community maintained, related repos

* https://github.com/ReproNim/schema-standardization
  * this repo hosts items, activities, and activity-set schemas, that mindlogger is able to render once they are imported on the admin panel
  * all files are **json-ld** files
* https://github.com/ReproNim/schema-ui
  * this repo renders the items, activities, and activity-sets on the schema-standardization repo
  * written in **Vue**
