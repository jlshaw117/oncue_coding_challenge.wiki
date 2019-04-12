## Trucks

column name        | data type  | details
-------------------|------------|---------
id                 | integer    | not null
name               | string     | not null
truck_start        | integer    | not null
truck_end          | integer    | not null
timestamp          | date       | not null

+ Index on :id, :truck_start, :truck_end 

## Jobs

column name        | data type  | details
-------------------|------------|---------
truck_id           | integer    | not null
name_of_user       | string     | not null
date_of_move       | date       | not null
start_time         | float      | not null
est_end_time       | float      | not null
timestamp          | date       | not null

+ Indexed on :date_of_move, :start_time, est_end_time
+ truck_id is a reference to the truck table