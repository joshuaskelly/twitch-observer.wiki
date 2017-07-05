# Overview

This tutorial will guide you through writing a simple Twitch chatbot in Python that greets viewers when they join a channel. Before we get started, there are a few things you will need:

## Requirements
- **Python** - Some basic Python understanding and a local installation of Python.
- **twitchobserver** - The twitchobserver Python package.
- **A Twitch.tv Account for the Chatbot** - It is advised to have a separate account for the chatbot. 

# Step 1: Create an Observer

The ```Observer``` class is the primary way of interacting with Twitch chat. The constructor takes a username and OAuth token. The OAuth token can be obtained from http://twitchapps.com/tmi. The code below uses the [context manager](https://docs.python.org/3/reference/datamodel.html#context-managers) syntax, which calls ```observer.start()``` and ```observer.stop()``` automatically. 

### Note:

To get chat events you will need to join at least one channel.

```python
from twitchobserver import Observer

with Observer('TwitchChatBot', 'oauth:abcdefghijklmnopqrstuvwxyz0123') as observer:
    observer.join_channel('channel')
```

# Step 2: Get Chat Events

Once connected to a channel, the Observer will begin to receive events. Calling ```Observer.get_events()``` will return a sequence of events that have occurred since the last time it was called. Typically events are processed by checking the ```event.type``` attribute and then performing some action. The [documentation](http://twitch-observer.readthedocs.io/en/latest) has more information about [TwitchChatEvents](http://twitch-observer.readthedocs.io/en/latest/#twitchchatevent).

```python
while True:
    for event in observer.get_events():
        if event.type == 'TWITCHCHATJOIN':
            # Do something with event
            pass
```

# Step 3: Send Chat Events

The Observer class has several methods to interact with chat. The most common is ```Observer.send_message(message, channel)``` which will send a message to the given channel. The [documentation](http://twitch-observer.readthedocs.io/en/latest) has more information about the [TwitchObserver API](http://twitch-observer.readthedocs.io/en/latest/#twitchchatobserver).

### Note:

It is probably a good idea to check if an event originated from the chatbot itself (although it can be entertaining to watch it endlessly chat with itself).

```python
if event.type == 'TWITCHCHATJOIN' and event.nickname != 'TwitchChatBot':
    observer.send_message('🍺 Welcome {}!'.format(event.nickname), event.channel)
```

# Final Code

That's it! You should now have a chat bot that greets new viewers with a '🍺 Welcome Kappa!' (or whatever their username may be). You can copy and paste the below to get going quickly. Just remember to use your Twitch username, OAuth token, and the channel you want to join.

```python
import time
from twitchobserver import Observer

with Observer('TwitchChatBot', 'oauth:abcdefghijklmnopqrstuvwxyz0123') as observer:
    observer.join_channel('channel')

    while True:
        try:
            for event in observer.get_events():
                if event.type == 'TWITCHCHATJOIN' and event.nickname != 'TwitchChatBot':
                    observer.send_message('🍺 Welcome {}!'.format(event.nickname), event.channel)

            time.sleep(1)

        except KeyboardInterrupt:
            observer.leave_channel('channel')
            break
```