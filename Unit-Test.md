UNIT TEST
For the unit test on the UI to work for angular apps, you have to make sure to follow these steps:
 Make sure that you have latest nodejs install. Once done, open terminal (preferably linux terminal like git bash or cmder) and try commands like npm or node
Make sure that you also have bower and yo installed too (npm install –g bower yo)
Install all the following plugins to get a successful unit test coverage:
a.      npm install -g karma-cli
b.     npm install -g karma-phantomjs-launcher
c.      npm install -g karma-jasmine
d.     npm install -g junit-reporter
e.      npm install -g karma-coverage
Once done, get the latest code from SVN (vantage-payday repo) and then in terminal, go to the portlet_static/angular directory and try to execute the karma start karma.conf.js
It should run a successful unit test on the ui. If for some reason, you get errors like karma-coverage is not installed locally then try to execute the following on the same portlet_static/angular level:
a.      npm install karma-phantomjs-launcher
b.     npm install karma-jasmine
c.      npm install junit-reporter
d.     npm install karma-coverage
Now, to check the unit test coverage, go to /projectName/angular/report/coverage/angular/PhantomJS 1.9.8 (Windows 7)/lcov-report/ and open index.html in google chrome. This gets updated real time every time the unit test is executed. So keep refreshing the page.