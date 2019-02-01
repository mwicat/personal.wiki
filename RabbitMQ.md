## Cluster status

```bash
rabbitmqctl cluster_status
```

## Remove node from cluster

```bash
rabbitmqctl forget_cluster_node rabbit@rabbit1
```

## Disable queueing

https://www.rabbitmq.com/blog/2014/01/23/preventing-unbounded-buffers-with-rabbitmq/

```bash
rabbitmqctl set_policy no-queue "^your_queue_name$" '{"max-length":0}' --apply-to queues -p your_vhost
rabbitmqctl set_policy limit-queue "^your_queue_name$" '{"max-length":100}' -p your_vhost --priority 3
```




