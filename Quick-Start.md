All of your application requests must be handled by one PHP file like `index.php`. Put following directives in your `.htaccess` file to achieve this goal:

```
RewriteEngine On
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^.*$ index.php [PT,L]
```

Now you can use Router class in the PHP file (here index.php) to route your application:

```
// Use this namespace
use MiladRahimi\PHPRouter\Router;

// Create brand new Router instance
$router = new Router();

// Map this function to home page
$router->get("/", function () {
    return "This is home page!";
});

// Dispatch all matched routes and run!
$router->dispatch();
```

Try the example in your server root directory (do not put it in a sub directory).
You will read how to use PHPRouter in projects in subdirectories in the rest of documentation.