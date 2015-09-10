Welcome to the AngularJs wiki!

<div class="content-view source-view"><div class="markup-content markup"><h1>cobalt angular generator</h1>
<blockquote><p>based on generator-cg-angular</p>
</blockquote><h2>TODO:</h2>
<ul>
  <li>build scripts for production and pre-production</li>
  <li>Git commit format, automate messaging</li>
  <li>Conventional changelog</li>
  <li>LESS build options</li>
</ul><p>Read more about <a href="https://github.com/cgross/generator-cg-angular">generator-cg-angular</a>. </p><p>The documentation that follows combines information from the cg angular generator as well as complementary information on how it has been modified to suit our application development requirements.</p><p>** Features</p>
<ul>
  <li>Follows best practices directory structure:
  <ul>
    <li>Each controller, service, filter, and directive are placed in their own file.</li>
    <li><em>Component based development</em>: all files related to a conceptual unit are placed together. For example, the controller, HTML, LESS, and unit test for a partial are placed together in the same directory.</li>
    <li>Integrates Bower for package management.</li>
    <li>Includes Yeoman subgenerators for directives, services, partials, filters, and modules.</li>
    <li>Integrates LESS and includes Bootstrap via the source LESS files allowing you to reuse Bootstrap vars/mixins/etc.</li>
    <li>Easily Testable - Each sub-generator creates a skeleton unit test. Unit tests can be run via <code>grunt test</code> and they run automatically during the grunt watch that is active during <code>grunt serve</code>.</li>
  </ul></li>
</ul><h2>Directory Layout</h2><p>All subgenerators prompt the user to specify where to save the new files. Thus you can create any directory structure you desire, including nesting. The generator will create a handful of files in the root of your project including <code>index.html</code>, <code>app.js</code>, and <code>app.less</code>. You determine how the rest of the project will be structured.</p><p>In this example, the user has chosen to group the app into an <code>admin</code> folder, a <code>search</code> folder, and a <code>service</code> folder.</p>
<pre><code>app.less ....................... main app-wide styles
app.js ......................... angular module initialization and route setup
index.html ..................... main HTML file
Gruntfile.js ................... Grunt build file
/admin ......................... example admin module folder
  admin.js ..................... admin module initialization and route setup
  admin.less ................... admin module LESS
  /admin-directive1 ............ angular directives folder
    admin-directive1.js ........ example simple directive
    admin-directive1-spec.js.... example simple directive unit test
  /admin-directive2 ............ example complex directive (contains external partial)
    admin-directive2.js ........ complex directive javascript
    admin-directive2.html ...... complex directive partial
    admin-directive2.less ...... complex directive LESS
    admin-directive2-spec.js ... complex directive unit test
  /admin-partial ............... example partial
    admin-partial.html ......... example partial html
    admin-partial.js ........... example partial controller
    admin-partial.less ......... example partial LESS
    admin-partial-spec.js ...... example partial unit test
/search ........................ example search component folder
  my-filter.js ................. example filter
  my-filter-spec.js ............ example filter unit test
  /search-partial .............. example partial
    search-partial.html ........ example partial html
    search-partial.js .......... example partial controller
    search-partial.less ........ example partial LESS
    search-partial-spec.js ..... example partial unit test
/service ....................... angular services folder
    my-service.js .............. example service
    my-service-spec.js ......... example service unit test
    my-service2.js ............. example service
    my-service2-spec.js ........ example service unit test
/img ........................... images (not created by default but included in /dist if added)
/dist .......................... distributable version of app built using grunt and Gruntfile.js
/bower_component................ 3rd party libraries managed by bower
/node_modules .................. npm managed libraries used by grunt
</code></pre><h2>Getting Started</h2><p>Prerequisites: Node, Grunt, Yeoman, and Bower. Once Node is installed, do:</p>
<pre><code>npm install -g grunt-cli yo bower
</code></pre><p>Next, install this generator:</p>
<pre><code>npm install -g generator-cg-angular
</code></pre><p>To create a project:</p>
<pre><code>mkdir MyNewAwesomeApp
cd MyNewAwesomeApp
yo cg-angular
</code></pre><h2>Grunt Tasks</h2><p>Now that the project is created, you have 3 simple Grunt commands available:</p>
<pre><code>grunt serve   #This will run a development server with watch &amp; livereload enabled.
grunt test    #Run local unit tests.
grunt build   #Places a fully optimized (minified, concatenated, and more) in /dist
</code></pre><p>When <code>grunt serve</code> is running, any changed javascript files will be linted using JSHint as well as have their appropriate unit tests executed. Only the unit tests that correspond to the changed file will be run. This allows for an efficient test driven workflow.</p><h2>Yeoman Subgenerators</h2><p>There are a set of subgenerators to initialize empty Angular components. Each of these generators will:</p>
<ul>
  <li>Create one or more skeleton files (javascript, LESS, html, spec etc) for the component type.</li>
  <li>Update index.html and add the necessary <code>script</code> tags.</li>
  <li>Update app.less and add the @import as needed.</li>
  <li>For partials, update the app.js, adding the necessary route call if a route was entered in the generator prompts.</li>
</ul><p>There are generators for <code>directive</code>,<code>partial</code>,<code>service</code>, <code>filter</code>, <code>module</code>, and <code>modal</code>.</p><p>Running a generator:</p>
<pre><code>yo cg-angular:directive my-awesome-directive
yo cg-angular:partial my-partial
yo cg-angular:service my-service
yo cg-angular:filter my-filter
yo cg-angular:module my-module
yo cg-angular:modal my-modal
</code></pre><p>The name paramater passed (i.e. 'my-awesome-directive') will be used as the file names. The generators will derive appropriate class names from this parameter (ex. 'my-awesome-directive' will convert to a class name of 'MyAwesomeDirective'). Each sub-generator will ask for the folder in which to create the new skeleton files. You may override the default folder for each sub-generator in the <code>.yo-rc.json</code> file.</p><p>The modal subgenerator is a convenient shortcut to create partials that work as modals for Bootstrap v3.1 and Angular-UI-Bootstrap v0.10 (both come preconfigured with this generator). If you choose not to use either of these libraries, simply don't use the modal subgenerator.</p><p>Subgenerators are also customizable. Please read <a href="CUSTOMIZING.md">CUSTOMIZING.md</a> for details.</p><h2>Submodules</h2><p>Submodules allow you to more explicitly separate parts of your application. Use the <code>yo cg-angular:module my-module</code> command and specify a new subdirectory to place the module into. Once you've created a submodule, running other subgenerators will now prompt you to select the module in which to place the new component.</p><h2>Preconfigured Libraries</h2><p>The new app will have a handful of preconfigured libraries included. This includes Angular 1.2, Bootstrap 3, AngularUI Bootstrap, AngularUI Utils, FontAwesome 4, JQuery 2, Underscore 1.5, LESS 1.6, and Moment 2.5. You may of course add to or remove any of these libraries. But the work to integrate them into the app and into the build process has already been done for you.</p><h2>Build Process</h2><p>The project will include a ready-made Grunt build that will:</p>
<ul>
  <li>Build all the LESS files into one minified CSS file.</li>
  <li>Uses <a href="https://github.com/ericclemmons/grunt-angular-templates">grunt-angular-templates</a> to turn all your partials into Javascript.</li>
  <li>Uses <a href="https://github.com/olov/ng-annotate">grunt-ng-annotate</a> to preprocess all Angular injectable methods and make them minification safe. Thus you don't have to use the array syntax.</li>
  <li>Concatenates and minifies all Javascript into one file.</li>
  <li>Replaces all appropriate script references in <code>index.html</code> with the minified CSS and JS files.</li>
  <li>(Optionally) Minifies any images in <code>/img</code>.</li>
  <li>Minifies the <code>index.html</code>.</li>
  <li>Copies any extra files necessary for a distributable build (ex. Font-Awesome font files, etc).</li>
</ul><p>The resulting build loads only a few highly compressed files.</p><p>The build process uses <a href="https://github.com/cgross/grunt-dom-munger">grunt-dom-munger</a> to pull script references from the <code>index.html</code>. This means that <strong>your index.html is the single source of truth about what makes up your app</strong>. Adding a new library, new controller, new directive, etc does not require that you update the build file. Also the order of the scripts in your <code>index.html</code> will be maintained when they're concatenated.</p><p>Importantly, grunt-dom-munger uses CSS attribute selectors to manage the parsing of the script and link tags. Its very easy to exclude certain scripts or stylesheets from the concatenated files. This is often the case if you're using a CDN. This can also be used to prevent certain development scripts from being included in the final build.</p>
<ul>
  <li><p>To prevent a script or stylesheet from being included in concatenation, put a <code>data-concat="false"</code> attribute on the link or script tag. This is currently applied for the <code>livereload.js</code> and <code>less.js</code> script tags.</p></li>
  <li><p>To prevent a script or link tag from being removed from the finalized <code>index.html</code>, use a <code>data-remove="false"</code> attribute.</p></li>
</ul></div></div>