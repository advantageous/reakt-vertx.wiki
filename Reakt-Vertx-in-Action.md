#### From a test using Vertx event bus
```java

    @Test
    public void fetchCount() throws Exception {
...

        /** Create the blocking promise for testing. */
        final Promise<Message<String>> messagePromise = Promises.<Message<String>>blockingPromise();

        eventBus.send("some-service",
                jsonMapper.toJson(Arrays.asList(0, 10_000)),
                new DeliveryOptions().addHeader("method", "fetchCount"), 
          /** Convert the promise into a Vert.x Handler<AsyncResult<Message<String>>> */
        convertPromise(messagePromise));

        /** Use the promise for testing. */
        assertTrue(messagePromise.success());
        final Expected<Message<String>> expect = messagePromise.expect();


        /** Use the promise expect. */
        assertTrue(expect.isPresent());

        /** Use the promise expect. */
        assertNotNull(expect.get());

        final String body = expect.get().body();
        assertTrue(Long.parseLong(body) > 0);
    }

```