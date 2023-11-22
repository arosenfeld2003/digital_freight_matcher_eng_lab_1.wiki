All terms are definitions that are in database

### location:
* stop_id
* x_cord
* y_cord

### stop:
* route_id
* request_id
//these refer to previous and next stop on the route
* next_stop // if has route id and no next, this is implicitly the last stop 
* prev_stop // if has route id and no next, this is implicitly the fist stop
* drop_time // effectively constant
* location

### Request:
* route_id
* origin stop
* dest stop
* value
* client

### package:
* request_id
* package_type

### package_type:
* volume
* weight
* cpm
* value
* name    

### truck:
* volume_cap
* weight_cap
* avg_speed
* cpm

### Route:
* truck_id
* max_time