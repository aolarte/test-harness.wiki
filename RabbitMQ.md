### Reset

    rabbitmqctl stop_app
    rabbitmqctl reset
    rabbitmqctl start_app

Removes everything:
* Users
* Vhosts
* Persistent messages
* Queues

## Admin console

    rabbitmq-plugins enable rabbitmq_management

Console at [http://localhost:15672/](http://localhost:15672/)
