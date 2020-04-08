# DATA MODEL

### USER Model

| ATTRIBUTE       | TYPE       | REQUIRED
|-----------------|----------- | ------
| name            | STRING     | yes
| email           | STRING     | yes
| password        | STRING     | yes
| phone           | STRING     | yes
| games           | [GAME]     | no
| shopping_records | [SHOPPING_RECORD] | no

### GAME Model
| ATTRIBUTE       | TYPE       | REQUIRED
|-----------------|----------- | ------
| name            | STRING     | yes
| category        | STRING     | yes
| developers      | STRING     | yes
| release_date    | DATE       | yes
| platforms       | [STRING]   | yes
| price           | NUMBER     | yes
| photo_url       | STRING     | yes
| description     | STRING     | yes

### SHOPPING_RECORD Model

| ATTRIBUTE       | TYPE        | DEFAULT
|-----------------|-------------| ------
| user            | ref: `User` 
| date            | DATE
| game            | ref: `Game`
| downloads       | number | 5
