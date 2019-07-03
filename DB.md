# DB columnName and columnType

## users

| user_id  |name | password | email| created_at | updated_at |
|:--------:|:----:|:--------:|:-----:|:----------:|:----------:|
|autoincrement|string|hash|string|timestamp|timestamp|

## ideas

|idea_id|title|idea_content|capacity|timelimit|idea_invisible|created_at|updated_at|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|autoincrement|string|string|int|datetime|bool|timestamp|timestamp

## coments

|coments_id|coment_content|created_at|coment_invisible|
|:-:|:-:|:-:|:-:|
|autoincrement|string|timestamp|bool|

## chat

|chat_id|room_id|content|created_at|
|:-:|:-:|:-:|:-:|
|autoincrement|int|timestamp|timestamp|

## user_technologys

|user_tech_id|user_id|user_tech_content|
|:-:|:-:|:-:|
|autoincrement|int|string|

## idea_technologys

|idea_tech_id|idea_id|idea_tech_content|
|:-:|:-:|:-:|
|autoincrement|int|string|
