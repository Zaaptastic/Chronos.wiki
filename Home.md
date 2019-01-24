Welcome to the Chronos wiki!

This is a WIP Project that aims to make it easy to regularly schedule reminders or job execution. Some potential features are:

1. Regular Email or Text Notifications, or scheduled one-off notifications
1. Regular Lambda function execution
    1. I know Scheduled Lambda exists, perhaps this will make it easier?


***

The current Project plan is to begin with the non-scalable solution, which involves simply using Lambda and SNS ad-hoc to create some personal use cases. Then I will use these use cases to build a more extensible solution for adding and managing Notification events.

***

# Database Design

Existing proposed structure with CloudWatch events periodically invoking a Lambda function, which in turn calls SNS. This, however, does not provide functionality to have an event ready in the far future. It's only really good at recurring events at a sent interval.

A subsequent solution would be to have the Lambda function poll a Database rather than simply send a message. The question then becomes what this Database should hold.

* Key: 
* SNS Topic ARN
* Distribution Channel (SMS, Email)
* Start Date
* Occurrence Frequency in Minutes (-1 for only once)