Welcome to Alan's fork of "AMP Start 2.0", templates from ampstart.com which have been merged into amp.dev. This project is porting them to also be rendered using Next.js.

# High level goals

* 

# Old templates

* [Clean up] Rename themes_1.zip to scenic.zip, themes_2.zip to beck_galo.zip, and e-commerce.zip to bikeshop.zip. Also rename the pages for these demos on amp.dev to match the new names (where required). This includes updating amp.dev redirects to the old pages and download files in https://github.com/ampproject/amp.dev/blob/future/platform/config/amp-dev-redirects.yaml 
* [Clean up] Consider moving all the `css/templates/*`, `img/templates/*`, and `templates/*` etc directories so there is just `templates/*`
  * E.g. `templates/gallery` has two subdirectories `vanilla` and `nextjs`