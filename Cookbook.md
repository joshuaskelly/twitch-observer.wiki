# Overview

Welcome to the Cookbook! Below you will find small examples/snippets (recipes) that are generally useful.

# Table of Contents

- [Voting](#voting)
- [Whisper Translator](#whisper-translator)

# Recipes

## Voting

The vote bot will join a channel and call a vote. Votes can be cast for 60 seconds and then the result will be displayed. Votes can be changed, but will only be tallied once.

```python
import time
from twitchobserver import Observer

votes = {}

def handle_event(event):
    if event.type != 'TWITCHCHATMESSAGE':
        return
        
    if event.message[0:2].upper() == '!Y':
        votes[event.nickname] = 1
        
    elif event.message[0:2].upper() == '!N':
        votes[event.nickname] = -1
        

observer = Observer('Nick', 'oauth:abcdefghijklmnopqrstuvwxyz0123')
observer.subscribe(handle_event)

observer.send_message('Voting has started!', 'channel')

observer.start()
observer.join_channel('channel')
time.sleep(60)
observer.unsubscribe(handle_event)

observer.send_message('Voting is over!', 'channel')

time.sleep(2)
tally = sum(votes.values())

if tally > 0:
    observer.send_message('The yeas have it!', 'channel')

elif tally < 0:
    observer.send_message('The nays have it!', 'channel')

else:
    observer.send_message('Its a draw!', 'channel')

observer.leave_channel('channel')
observer.stop()
```

## Whisper Translator

The Whisper Translator bot will translate chat to your native language and whisper it to you. Note the example uses the Google Translate API which requires an account, but should be easily adaptable to any translation service.

```python
import goslate
from twitchobserver import Observer

gs = goslate.Goslate()

nick = 'user_nick'
channel = 'channel'
native_lang_id = 'en'

with Observer('bot_nick', 'oauth:abcdefghijklmnopqrstuvwxyz0123') as observer:
    observer.join_channel(channel)

    while True:
        try:
            for event in observer.get_events():
                if event.type == 'TWITCHCHATMESSAGE' and event.nickname != observer._nickname and event.message:
                    language_id = gs.detect(event.message)

                    if language_id != native_lang_id:
                        translation = gs.translate(event.message, native_lang_id)
                        language_name = gs.get_languages()[language_id]

                        observer.send_whisper(nick, '{}({}): {}'.format(event.nickname, language_name, translation))

        except KeyboardInterrupt:
            observer.leave_channel(channel)
```