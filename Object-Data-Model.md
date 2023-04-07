Record:
```
  id:          String      // unique (PK)
  latitude:    Number      // between -90 and +90
  longitude:   Number      // between -180 and +180
  timestamp:   Date
  driver_id:   String
  slip_score:  Number
```

User:
```
  id:          String      // unique (PK)
  name:        String
  is_manager:  Boolean     // default to false
  company_id:  String
```