# Overview

The Observer class has methods to receive events both synchronously and asynchronously. Which you use is a matter of personal taste.

# Synchronous

The ```Observer.get_events()``` method returns a sequence of ```ChatEvents``` for processing.

```python
observer.start()
observer.join_channel('channel')

while True:
    try:
        for event in observer.get_events():
            """ Do something with the event """
            
    except KeyboardInterrupt:
        break

observer.leave_channel('channel')
observer.stop()
```

# Asynchronous

The ```Observer.subscribe(callback)``` method takes a callback that is invoked when Twitch chat messages are recieved. 

```python
 def event_handler(event):
     """ Do something with the event """
     
 observer.subscribe(event_handler)
 observer.start()
 observer.join_channel('channel')

 # Wait a while

 observer.leave_channel('channel')
 observer.stop()
```