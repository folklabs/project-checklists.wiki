# Drush makefile

This draft file sketches out how we might build a drush makefile to setup all the basic parts of all our Drupal projects:

### Base installation

* Grab the most up-to-date version of Drupal
* Set up a database with strong passwords
* Is it possible to automate getting this initial build into Git and then onto Pantheon using the terminal?

***

# Site configuration
* Apply standard settings and confirmations
* Apply fixes and patches to known issues
* backup settings
* & run an initial backup
* security
* run a cron job


# Install modules
Add vital base modules

### Admin
* [contextual administration]()
* [adminimal_admin_menu](https://www.drupal.org/project/adminimal_admin_menu)
* [admin](https://www.drupal.org/project/admin)
* [*OR* admin_menu](https://www.drupal.org/project/admin_menu)
* [module_filter](https://www.drupal.org/project/module_filter)
* [views](https://www.drupal.org/project/views)
* [rules](https://www.drupal.org/project/rules)
* [token](https://www.drupal.org/project/token)
* [google_analytics ](https://www.drupal.org/project/google_analytics)
* [fast permissions administration](https://www.drupal.org/project/fpa))
* [eu_cookie_compliance](https://www.drupal.org/project/eu_cookie_compliance)
* [custom contextual links - ccl](https://www.drupal.org/project/ccl) - lets you add your own links to the contextual links on blocks and other elements

* [nodeblock](https://www.drupal.org/project/nodeblock) - specify content types as blocks, allowing content managers to edit block content without access to block admin page

***


### Admin theme
* [admin_views](https://www.drupal.org/project/admin_views)
* [adminimal_admin_menu](https://www.drupal.org/project/adminimal_admin_menu)
* [adminimal_theme](https://www.drupal.org/project/adminimal_theme)

* [ ] Apply fixes to base modules

***


### Users & User management
All configuration relating to users and profiles
* Configure a base set of user types:
    * Authenticated user
    * Author
    * Editor / Community Manager
    * Administrator (as opposed to User-1)
* Create a sets of 5 users of each user type
* Upload a set of user profile images and add them to the user profiles

***


### Content authoring
* [linkchecker](https://www.drupal.org/project/linkchecker)
* [linkit](https://www.drupal.org/project/linkit)
* [Paste Format](https://www.drupal.org/project/pasteformat)
* [Paragraphs](https://www.drupal.org/project/paragraphs)

* TODO: Add @Mention module and Markdown authoring module


### Images and media
* [Insert](
* [Image Cropping tool]()
* [picture](https://www.drupal.org/project/picture)
* [image_resize_filter](https://www.drupal.org/project/image_resize_filter)

***


### Content provisioning
It's tough to style and construct a site with no content in it so we should aim to get real content into the site as early as possible

***


### Developer tools

* [devel](https://www.drupal.org/project/devel)
* Add standard libraries
* [habitat](https://www.drupal.org/project/habitat)
* [environment_indicator](https://www.drupal.org/project/environment_indicator)
* [](https://www.drupal.org/project/)

***


### Theming tools & front end code tools

* [devel_themer](https://www.drupal.org/project/devel_themer)
* [fences](https://www.drupal.org/project/fences)
* [breakpoints](https://www.drupal.org/project)
* [responsive_menus](https://www.drupal.org/project/responsive_menus)
* [block class]() - add a class to any block

***


### Front end and UI enhancements
* [Chosen](https://www.drupal.org/project/chosen) - jQuery plugin to improve <select> elements

* [ ] Download base theme (Foundation)
* [ ] Add libraries and themer tools
* [ ] Configure base theme settings and set new theme as default

***


### Information architecture (Paths, Breadcrumbs, Menus & Hierarchy)

* [menu_position](https://www.drupal.org/project/menu_position)
* [pathologic](https://www.drupal.org/project/pathologic) - cleans up links entered into wysiwyg
* [menu_trail_by_path](https://www.drupal.org/project/menu_trail_by_path) - sets breadcrumb by path of page (not needed for D8)

***


### Mail and notifications

* [mailcomment](https://www.drupal.org/project/mailcomment) - allow users to reply to comments via email (a la Basecamp)









