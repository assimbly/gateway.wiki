Throttles a message on an ActiveMQ queue.

## Path

Name of the queue 
   
## Options

| Name       | Description                                       | Default | Type           |
|------------|---------------------------------------------------|---------|----------------|
| timePeriod | Time in milliseconds a message waits on the queue | 5000    | int            |
| maxRequests| Maximum number of waits                           | 1       | int            |