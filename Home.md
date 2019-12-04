Welcome to Alan's fork of "AMP Start 2.0", templates from ampstart.com which have been merged into amp.dev. This project is porting them to also be rendered using Next.js.

# High level goals

* Break up the CSS of existing templates into cleaner, smaller CSS fragments that are easier to reuse across projects

# Old templates

* [Clean up] Rename `themes_1.zip` to `scenic.zip`, `themes_2.zip` to `beck_galo.zip`, and `e-commerce.zip` to `bikeshop.zip`. Also rename the pages for these demos on amp.dev to match the new names (where required). This includes updating amp.dev redirects to the old pages and download files in https://github.com/ampproject/amp.dev/blob/future/platform/config/amp-dev-redirects.yaml 
* [Clean up] Consider moving all the `css/templates/*`, `img/templates/*`, and `templates/*` etc directories so there is just `templates/*`
  * E.g. `templates/gallery` has two subdirectories `vanilla` (old system using partials) and `nextjs`
  * All the files for the old scheme are moved under `templates/gallery/vanilla` (CSS, images, etc)
  * The build script is updated so you run `yarn run build` in the subdirectory to create the ZIP file - the top most build script just jumps into all subdirectories and builds them.

# Next.js templates

* Initially creating a top level `nextjs` directory with a subdirectory per template `nextjs/gallery` etc. Once all the old templates have been pushed into `templates/gallery/vanilla` directories, then can move the `nextjs/*` directories under the `templates` directory.
* Put all files for AMP script in the template directory. This should have a working package.json file so you can run `yarn run dev` to try out (and developer/test) the project. Do not share CSS files with the `vanilla` directory.
* Sebastian is creating an AMP component library in TypeScript, automatically generated from the AMP core source code (so all the attributes are automatically kept up to date). This will be then released as an NPM package and the Next.js directories will import the files form there.

# amp.dev changes

* Alan has a series of uncommitted changes to amp.dev to allow browsing of the component tree for the Next.js components created using anything else.
* One of the outstanding requests from Paul Bakaus is to get the 