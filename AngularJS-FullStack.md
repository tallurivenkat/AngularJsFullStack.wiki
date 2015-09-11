Assuming you already have Node.js on your system, you can install these tools with these commands:

$ npm install -g grunt-cli
$ npm install -g yo
$ npm install -g bower
$ npm install -g generator-angular-fullstack
Once that’s done you need to create a project directory and change directories into it:

$ mkdir my-angular-project && cd $_
Now for the fun part: running the generator. Kick it off with this command:

$ yo angular-fullstack dashboard-app
We are calling our app “dashboard-app”, because it’s going to be a dashboard for users who visit our website. The generator will ask you several questions, such as which templating engine to use. We’re sticking to vanilla HTML/CSS/JS for this guide, the only opinionated choice we are making is to the the 3rd-party UI Router instead of Angular’s default $route service. Here are the choices that we made:

# Client

? What would you like to write scripts with? JavaScript
? What would you like to write markup with? HTML
? What would you like to write stylesheets with? CSS
? What Angular router would you like to use? uiRouter
? Would you like to include Bootstrap? Yes
? Would you like to include UI Bootstrap? No

# Server

? Would you like to use mongoDB with Mongoose for data modeling? No
Assuming everything installs OK you should now have the default project in place. Use this Grunt command to start the development server and see the application:

$ grunt serve
