# Admin
How to check if user has needed privileges?
```
<?php
require('includes/check_login.php');
if (check_login(true)) {
    echo 'current user is admin';
}
?>
```