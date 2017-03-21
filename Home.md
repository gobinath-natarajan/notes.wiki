Welcome to the Kafka wiki!


How about message ordering?
 - Ordering is guaranteed for a topic within a partition not across
Will the message gets deleted?
 - Will never gets deleted after consumption
How to identifu a unique message?
 - Topic + partition id + offset
How long the data is saved?
 - based on the retention policy set for the topic
Different read commits?
 - At most once 
    - Read message -> commit the offset -> process message
    - if Consumer crashes in b/w step 2 and 3 - lead to message loss without processing
 - At least once - (default)
    - Read Message -> process message -> commit offset
    - if Consumer crashes in b/w step 2 and 3 - lead to processing duplicate message
 - Exactly once 
    - read message -> process message -> commit message output  & offset to transactional system
    - reduces the throughput