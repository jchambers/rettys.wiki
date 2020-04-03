The official Redis docs on pub/sub are a little vague in places. This page adds some details found through testing and experimentation to fill in some of the gaps.

## Official documentation

- https://redis.io/topics/pubsub

## Subscribing/unsubscribing

- Issuing an `UNSUBSCRIBE` or `PUNSUBSCRIBE` command with a defined list of channels/patterns will yield a response array for each named channel/pattern, _even if_ the client wasn't subscribed to that channel/pattern in the first place. For example:

```
WRITE: *4\r\n$10\r\nPSUBSCRIBE\r\n$4\r\ntest\r\n$1\r\na\r\n$1\r\nb\r\n
WRITE: *4\r\n$12\r\nPUNSUBSCRIBE\r\n$4\r\ntest\r\n$1\r\nc\r\n$1\r\nd\r\n
READ:  *3\r\n$10\r\npsubscribe\r\n$4\r\ntest\r\n:1\r\n
READ:  *3\r\n$10\r\npsubscribe\r\n$1\r\na\r\n:2\r\n
READ:  *3\r\n$10\r\npsubscribe\r\n$1\r\nb\r\n:3\r\n
READ:  *3\r\n$12\r\npunsubscribe\r\n$4\r\ntest\r\n:2\r\n
READ:  *3\r\n$12\r\npunsubscribe\r\n$1\r\nc\r\n:2\r\n
READ:  *3\r\n$12\r\npunsubscribe\r\n$1\r\nd\r\n:2\r\n
```