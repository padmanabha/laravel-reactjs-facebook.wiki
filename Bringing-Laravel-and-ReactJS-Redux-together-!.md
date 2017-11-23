Welcome to the laravel-reactjs-facebook wiki!

Prerequisites:
Basic Knowledge of PHP 7 and Laravel Framework
Basic ReactJS Concepts and JSX &ES6

Installation:
Git clone https://github.com/padmanabha/laravel-reactjs-facebook.git 

Set your virtual host to public folder in Apache (httpd-vhosts.conf)
 
* <VirtualHost *:80>
*     DocumentRoot "path\to\public"
*     ServerName your.localdomain                  \\app url will be  http://your.localdomain 
* </VirtualHost>

* cd \public folder
run npm install

* To start development on webpack dev server run 
npm start

* To start development on Apache on dev mode run
npm run watch

* To build production version on test on Apache run
Npm run build:prod


Description
Laravel 5.x does provide package to compile our assets (I,e js and css, scss) please refer the blow link for the docs 
https://laravel.com/docs/5.5/mix
mix is wrapper api for webpack so webpack configuration becomes specific to laravel so Its good idea to have our own package.json and webpack config so UI app can be ported to any other server easily.

My Approch
The idea here is to render index file from laravel using blade template i.e index.blade.html.
And load bundle js and css file from the public folder (public/dist).
For development purpose its better to use webpack dev server so we use index.blade.html as template for Html Webpack Plugin with inject false.

In webpack.config.js Add these lines to copy our index.blade.html to index.html to run on webpack dev server
Note: its already added in the project

const HtmlWebpackPluginConfig = new HtmlWebpackPlugin({
  template: '../resources/views/index.blade.php',
  filename: '../index.html',
  inject: false
});

The project demonstrates few functionalities of facebook like authentication, listing the feed, adding new post etc.

Please feel free to use and modify it and write to me If you have any suggestion to below email id

padmanabha.bangalore@gmail.com


Thanks
Padmanabha
