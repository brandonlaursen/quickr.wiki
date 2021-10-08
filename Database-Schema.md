[Link to dbdiagram](https://dbdiagram.io/d/61609faa940c4c4eec8c8314)

![](https://i.postimg.cc/Pr1wDyz8/Screen-Shot-2021-10-08-at-4-13-02-PM.png)

## `Users`
Column Type   | Data type     | Details       |
------------- | ------------- | ------------- |
id            | integer       | not null, primary key |
username      | varchar(25)   | not null, unique |
email         | vachar(100)   | not null, unique |
hashedPassword| varchar       | not null      |
profilPicUrl  | varchar       | not null      |


## `Car`
Column Type   | Data type     | Details       |
------------- | ------------- | ------------- |
id            | integer       | not null, primary key |
userId        | integer       | not null, foreign key |
showroomId    | integer       | not null, foreign key |
imageUrl      | varchar       | not null      |
description   | textarea      | not null      |

## `Showroom`
Column Type   | Data type     | Details       |
------------- | ------------- | ------------- |
id            | integer       | not null, primary key |
userId        | integer       | not null, foreign key |
title         | varchar(255)  | not null, foreign key |
description   | textarea      | not null      |

## `Comments`
Column Type   | Data type     | Details       |
------------- | ------------- | ------------- |
id            | integer       | not null, primary key |
userId        | integer       | not null, foreign key |
carId         | integer       | not null, foreign key |
description   | textarea      | not null      |
