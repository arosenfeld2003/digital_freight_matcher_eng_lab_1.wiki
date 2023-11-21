All terms are definitions that are in database

location:
  stop_id

stop:
  route_id
  next_stop // if has route id and no next, it is implicitly the last stop
  prev_stop // if has route 
  drop_time // effectively constant
  location

Request:
  route_id
  origin stop
  dest stop
  client

package:
  request_id
  package_type

package_type:
  volume
  weight
  value
  name    

truck:
  volume_cap
  weight_cap
  avg_speed
  cpm

Route:
  truck_id
  max_time