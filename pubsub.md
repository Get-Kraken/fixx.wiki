
_(pubsub) Publish-Subscribe pattern: [read more on Wikipedia]_

***

## Use case:
The *pubsub* pattern can be used to send event driven messages to distributed listeners. For example, if you wanted functions to fire on window resize, a _subscription_ can be created with an associated method. Events can then _publish_ messages to the subscribers of the same name, in this case, window resize.

***

### Available methods:

To create a *subscription*:

```javascript
ƒ.subscribe('my-subscription-name', function(){/* do stuff here */});
```

To unsubscribe a previously created *subscription*:

```javascript
ƒ.unsubscribe('my-subscription-name');
```

To publish to *subscribers*:

```javascript
ƒ.publish('my-subscription-name');
```

***

[added v1.1.0]  

[read more on wikipedia]: https://en.wikipedia.org/wiki/Publish%E2%80%93subscribe_pattern