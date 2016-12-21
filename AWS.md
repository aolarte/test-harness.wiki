
## Queues 

Delete all queues that match a pattern:

    aws sqs list-queues | grep aolarte | sed  "s/,//" | xargs -n 1 aws sqs delete-queue --queue-url

Purge all queues that match a pattern:

    aws sqs list-queues | grep aolarte | sed  "s/,//" | xargs -n 1 aws sqs purge-queue --queue-url

## Topics

Delete all topics: 

    aws sns list-topics | grep aolarte | awk '{print $2}' | xargs -n 1 aws sns delete-topic --topic-arn