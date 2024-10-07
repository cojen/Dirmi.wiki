For writing tests which use Dirmi, the easiest thing to do is to create an [`Environment`](https://cojen.github.io/Dirmi/javadoc/org.cojen.dirmi/org/cojen/dirmi/Environment.html) which uses a local [`Connector`](https://cojen.github.io/Dirmi/javadoc/org.cojen.dirmi/org/cojen/dirmi/Connector.html#local(org.cojen.dirmi.Environment)):

```java
    Environment env = Environment.create();
    env.connector(Connector.local(env));
```

The `Environment` instance is now is acting as both the client and the server.

```java
    // Export the root server-side object.
    env.export("main", new TestObjServer());

    // Access the client-side session and the root remote object.
    Session<TestObj> session = env.connect(TestObj.class, "main", null);
    TestObj test = session.root();
```

Testing in this fashion doesn't use true network sockets, but instead uses process-local pipes. To test with actual sockets without worrying about port collisions, create a `ServerSocket` which automatically selects an available port:

```java
    // Passing 0 indicates that the port number should be automatically selected.
    ServerSocket ss = new ServerSocket(0);
    int localPort = ss.getLocalPort();

    Environment serverEnv = Environment.create();
    serverEnv.export("main", new TestObjServer());
    serverEnv.acceptAll(ss);

    Environment clientEnv = Environment.create();
    // Connect with the local port which was automatically selected.
    Session<TestObj> session = clientEnv.connect(TestObj.class, "main", "localhost", localPort);
    TestObj test = session.root();
```

Be sure to close both environments when the test finishes to ensure that all sockets are closed.

### Connection failure testing

A background [ping](https://cojen.github.io/Dirmi/javadoc/org.cojen.dirmi/org/cojen/dirmi/Environment.html#pingTimeoutMillis(int)) task detects when a session can no longer communicate with its remote peer, and it initiates a reconnect sequence when this happens. In the meantime, all operations against existing remote objects will throw a remote exception. Objects which are [`Restorable`](https://cojen.github.io/Dirmi/javadoc/org.cojen.dirmi/org/cojen/dirmi/Restorable.html) (including the root object) should automatically work again when the reconnect completes. To test this behavior, an explicit [`reconnect`](https://cojen.github.io/Dirmi/javadoc/org.cojen.dirmi/org/cojen/dirmi/Session.html#reconnect()) can be initiated at any time.

```java
    Session<?> session = Session.access(obj);
    session.reconnect();
```

To control how responsive the reconnect is, adjust the [reconnect delay](https://cojen.github.io/Dirmi/javadoc/org.cojen.dirmi/org/cojen/dirmi/Environment.html#reconnectDelayMillis(int)). To have any effect, this setting must be made against the environment before connecting the session.

