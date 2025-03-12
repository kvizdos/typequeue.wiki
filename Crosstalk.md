## Coding without interacting with SQS

The real power of the `MockConsumers/Dispatchers` comes in when you're developing: they have full channel support. This means that you can code (and run) your program "live", without actually hitting SQS. This can save valuable time and money.

Check out [Cross Talk Tests](./pkg/typequeue_mocked/tests/crosstalk_test.go) to learn how to set this up; it's super easy.

You can also use `build tags` to say like "stub-sqs" to make this easy to turn on / off!

(this page needs some work, drop an issue if you need help!)
