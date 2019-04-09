# Employer privileges
There are three types of privileges:
1. CAN_ACCEPT
2. CAN_RENAME
3. CAN_PRIV

They are defined in the database and in the check_employer_privileges.php/Priv class.

```
<?php
class Priv extends Enum {
    const CAN_ACCEPT = 'can_accept';
    const CAN_RENAME = 'can_rename';
    const CAN_PRIV = 'can_priv';
    const GENERAL = 'general';
}
?>
```
How to check if user has needed privileges?

```
<?php
check_employer_privileges($employer_id, Priv $priv)
?>
```
Example, check if the current user has any of these prvileges:
```
<?php
require('includes/check_employer_privileges.php');
if (check_employer_privileges($_SESSION['user_employer_id'], new Priv(Priv::GENERAL))) {
     echo 'user has the at least one of these privileges';
}
?>
```