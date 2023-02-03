# TimeCase FAQ

## I want to avoid the “Welcome” page and send users directly to the login page.
set default route to be the login page, search _app_config.php and replace this:
```
'GET:' => array('route' => 'Default.Home'),
```
with this:
```
'GET:' => array('route' => 'User.LoginForm'),
```

## Is it possible to display the report for entire month instead of one day?
yes, change inside templates/ReportsListView.tpl.php this line:
```
<input type="text" value="<?php echo date('Y-m-d')?>" id="start" class="date-picker input-large">
```
      
with this line:
```
<input type="text" value="<?php echo date('Y-m-d', mktime(0, 0, 0, date("n"), 1))?>" id="start" class="date-picker input-large">
```
      
you can also use first day of current week with this code:
```
<input type="text" value="<?php echo date('Y-m-d', strtotime('monday this week'))?>" id="start" class="date-picker input-large">
```

## Can I add or remove certain columns from tables layout?
Yes, you can tweak template *.tpl.php files inside templates folder. For most table layouts there will be some hidden columns under comments. You can uncomment additional columns, hide existing columns by putting them inside comment block or rearrange them to fit your specific needs. Be sure to adjust table cell (td) as well as table header (th) elements.

You can identify adjustable layout elements by searching for this string “UNCOMMENT TO SHOW ADDITIONAL COLUMNS”.

## I forgot admin password
You can clear admin password by executing this sql query:
```
update users set password = '' where username = 'admin';
```
After that you can login with admin/admin123 and update any other password.

## I need to alter html report.
You can do that in RenderHTML function in this file:
```
timecase/libs/Controller/ReportsController.php:255
```

## How can I adjust default session login timeout?
Put this on top of your index.php file after php opening tag:
```
session_set_cookie_params(604800,"/"); // 7 days 60*60*24*7
```
If you have additional session-related problems, add this as well:
```
ini_set('session.save_path',realpath('.').'/database');
ini_set('session.gc_maxlifetime',604800);
```
      

