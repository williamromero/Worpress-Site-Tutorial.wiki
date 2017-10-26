## WORDPRESS THEME DEVELOPMENT

### Add project to Github
<pre>
  git init
  git add README.md
  git commit -m "first commit"
  git remote add origin git@github.com:williamromero/Worpress-Site-Tutorial.git
  git push -u origin master
</pre>

Check if the project is in the right remote:
<pre>
  git remote -v
</pre>

### About wordpress

See: [Wordpress Hierarchy](wphierarchy.com)

### Create an Wordpress Instalation
<pre>
  create database <b>dbname</b>;
  grant usage on *.* to <b>username</b>@localhost identified by <b>'password'</b>;
  grant all privileges on <b>dbname</b>.* to <b>username</b>@localhost;
</pre>

### Create an Wordpress Theme

1. Create a folder with the name we want to call project

<pre>
  mkdir <b>name_of_folder</b>
</pre>

2. Generate a **sass** folder and **style.scss** file:

<pre>
  mkdir sass
  touch style.scss
  sass --watch style.scss:../style.css
</pre>

3. Create style.css file and add inside the next info:

<pre>
/*
Theme name: WR Main Theme
Author: Webres Studio
Author URI: https://www.webres-studio.com/
Description: Main template with a lot of features to build a strong website which responds to the new requeriments in technology that exists on present.
Version: 1.0
License: GNU General Public License v2 or later
License URI: http://www.gnu.org/licenses/gpl-2.0.html
Tags: responsive, colors, new technology, website
*/
</pre>

4. Create the template image which will be displayed with a size of 800px/600px

5. Create index.php file
<pre>
  touch index.php
</pre>

6. Create functions.php file
<pre>
  touch functions.php
</pre>

7. Create a JS folder to store javascript files and *script.js* file inside of it to handle other JS files:
<pre>
  mkdir js
  cd js
  touch scripts.js
</pre>

After that, activate the theme we already create.

### Working with CSS and CS in Wordpress Themes

Inside SASS folder, create a file called **variables.scss** and **partials.scss**:

<pre>
  touch sass/variables.scss
  touch sass/partials.scss
</pre>

After that, create the assets folder where will be placed every style content:

<pre>
  mkdir src
  mv sass src
</pre>

Now, we willl run the compiler from Sass to Css, inside the Sass folder:
<pre>
  sass --watch style.scss:../../css/style.css
</pre>

After that, add the functions and actions to load the main files of JS and CSS inside the **functions.php**:
<pre>
<?
  function theme_styles() {
    wp_enqueue_style( 'bootstrap_css', 'https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0-beta.2/css/bootstrap.min.css' );
    wp_enqueue_style( 'main_css', get_stylesheet_directory_uri() . '/css/style.css', array(), '1.1', 'all' );
  }
  add_action( 'wp_enqueue_scripts', 'theme_styles');

  function theme_js() {
    global $wp_scripts;
    wp_enqueue_script( 'bootstrap_js', 'https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0-beta.2/js/bootstrap.min.js');
    wp_enqueue_script( 'main_js', get_stylesheet_directory_uri() . '/js/scripts.js', array('jquery'), '1.1', false );
  }
  add_action( 'wp_enqueue_scripts', 'theme_js');
?>
</pre>

Last step, to add those elements to our Wordpress Theme, we need to add the next line to our **index.php** file. This line, loads every action or filter which were created to run when website starts:

<pre>
  &lt;?php wp_head(); ?&gt;
</pre>

### Set header and footer in our themes

To set header and footer, we need to create the files where will be added on our theme in the root of it:
<pre>
  # Root theme folder
  touch header.php footer.php
</pre>

Now, inside this add the code which will be used to the header and footer inside those files, and later, insert the next tags on the index.php file:
<pre>
  &lt;?php get_header(); ?&gt;
  &lt;?php get_footer(); ?&gt;  
</pre>

After that, insert the **responsive.scss** file inside the **SASS** folder and add it into the **style.scss** file.
<pre>
  touch theme/src/sass/<b>responsive.scss</b>
</pre>

