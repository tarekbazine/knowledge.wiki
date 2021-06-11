
* Running trouble some (legacy) sql files 

```sql
SET SESSION sql_require_primary_key=0;
SET @OLD_FOREIGN_KEY_CHECKS=@@FOREIGN_KEY_CHECKS; 
SET FOREIGN_KEY_CHECKS=0;   

<--- content goes here 

SET FOREIGN_KEY_CHECKS=@OLD_FOREIGN_KEY_CHECKS;
```