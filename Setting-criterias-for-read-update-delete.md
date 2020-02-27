# Setting criterias for read/update/delete
Setting criterias should follow the following format:
```php
<?php

$oCRUD->read( null, array(
    'userLike' => array(
        'field' => 'userName',
        'value' => '%developer%',
        'type' => 'LIKE'
    )
) );
```
### The following types are supported
- LIKE *
- =
- &
- >
- <
- %
- NOT / !
- IN *
- NOT_IN *
_*: Make sure to encapsulate the value in the appropriate character, i.e the example above. For operators as IN and NOT_IN, you should encapsulate the value with paranthesis._