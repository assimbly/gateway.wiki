Throttles on or more messages in memory.

## Path

Name of the cookie
   
## Options

| Name               | Description                                                                              | Default         | Type           |
|--------------------|------------------------------------------------------------------------------------------|-----------------|----------------|
| maximumrequestcount| The maximum number of messages to throttle per request.                                  | org.assimbly    | int            |
| timeperiod         | Sets the time period in milliseconds during which the maximum request count is valid for.|                 | int            |
| asyncDelayed       | Enables asynchronous delay which means the thread will not block while delaying.         | true            | boolean        |
| rejectExecution    | Whether or not throttler throws the ThrottlerRejectedExecutionException when the exchange exceeds the request limit Is by default | false           | boolean|

## More info

[Camel documentation](https://camel.apache.org/components/3.20.x/eips/throttle-eip.html)