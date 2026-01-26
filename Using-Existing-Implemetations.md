To ease the development process for most mods I decided to create a few `ApiIntegration` implementations bundled with the lib itself.

> Right now there is only one implementation, for [twitch.tv](https://twitch.tv)

***
## Initialization
To initialize an instance of the TwitchIntegration implementation, we will need to create an `ApiConfig` instance.
Use `ApiConfig.Builder` to create the instance with specified parameters.

```java
ApiConfig.Builder configBuilder = new ApiConfig.Builder();
```
Every `ApiIntegration` derivative will need custom params for specified web resource, i.e. api keys, tokens, urls, ids, etc.
For that reason there are two internal `Map`s, for `Auth` params and for `Api` params. They are actually just two empty `Map<String, String>` objects, the division is purely for better organization.

To put the data in the config, use `.withAuthParam(key, param)` and `.withApiParam(key, param)` respectively.

You can also put a custom name for your Integration with `.withApiName(string)`. If you don't do that, the integration will call itself `"Anonymous API"`. This name is used for logging purpossess.

You'll probably want to intercept some exceptions and errors that might be raised when working with `ApiIntegration`. For that reason you can put your custom handler with `.withErrorHandler( (exception, context) -> {} )`. In this case `context` is an instance of `ApiContext` class.

And ofcourse, you would need to enable atleast one `event`, or else you won't be able to observe anything. To enable an event, use `.enableEvent(apiEvent.class)`

Finally, for `TwitchIntegrationImpl` you will need to write something like this:
```java
ApiConfig.Builder configBuilder = new ApiConfig.Builder();
configBuilder
	.enableEvent(TwitchEventTypes.getInstance().INTEGRATION_REFRESH_TOKEN)
	.enableEvent(TwitchEventTypes.getInstance().CHANNEL_CHAT_MESSAGE)
	.withApiName("Twitch-API")
	.withAuthParam("clientId", "xxx")
	.withAuthParam("clientSecret", "xxx")
	.withAuthParam("accessToken", "xxx")
	.withAuthParam("refreshToken", "xxx")
	.withApiParam(
		"channel.chat.message",
		"{\"broadcaster_user_id\": \"xxx\", \"user_id\": \"xxx\"}"
	)
	.withErrorHandler(
		(ex, context) -> {
			LOGGER.error("{}", ex.toString());
			if (Minecraft.getInstance().player != null) {
				Minecraft.getInstance().execute(
					() -> Minecraft.getInstance().player.displayClientMessage(
						Component.literal("§cTwitch error: " + ex), false)
				);
			}
		}
	)
```

Pay attention for the next part:
```java
.withApiParam(
	"channel.chat.message",
	"{\"broadcaster_user_id\": \"xxx\", \"user_id\": \"xxx\"}"
)
```
Specifically for `TwitchIntegrationImpl` it is important to include a corresponding string representing the [Condition](https://dev.twitch.tv/docs/eventsub/eventsub-reference/#channel-chat-message-condition) json object for each subscription type used.

In the example above, we enable `CHANNEL_CHAT_MESSAGE` and because of that we need to include corresponding [Channel Chat Message Condition](https://dev.twitch.tv/docs/eventsub/eventsub-reference/#channel-chat-message-condition:~:text=Channel%20Chat%20Message%20Condition)

As for `INTEGRATION_REFRESH_TOKEN`, it is a custom internal event that is fired every time the `TwitchIntegrationImpl` refreshes given tokens. You should use this event later to save new access and refresh tokens for later usage between runs.

Config is ready to be used now, so you should create an instance of `TwitchIntegrationImpl` like that:
```java
TwitchIntegrationImpl twitch = new TwitchIntegrationImpl(configBuilder.build());
```

***

## Subscriptions
Subscription is pretty easy, so I will show an example just for the events we enabled previously.

To subscribe to an event, write this:
```java
twitch.subscribe(
	TwitchEventTypes.getInstance().CHANNEL_CHAT_MESSAGE,
	(event) -> {
		String nickname = ((TwitchChatMessageEvent) event).getChatterUserLogin();
		String message = ((TwitchChatMessageEvent) event).getMessageText();
		if (!message.startsWith("!")) {
			// log twitch chat message that is not a command
			LOGGER.info("[{}]: {}", nickname, message);
		}
	}
);
```
Here, `event` is an instance of `TwitchEvent` that derives from `ApiEvent` class. But, when `TwitchIntegrationImpl` publishes an event, it does such with a corresponding class that derives from `TwitchEvent`, so, knowing what event you are subscribing to, you can safely cast `event` to the corresponding class, i.e. `TwitchChatMessageEvent`.

Another example:
```java
twitch.subscribe(
	TwitchEventTypes.getInstance().INTEGRATION_REFRESH_TOKEN,
	event -> {
		// using another mod, cloth-config, to manage tokens and other user data
		CONFIG.twitchIntegration.accessToken = ((TwitchIntegrationRefreshTokenEvent) event).getAccessToken();
		CONFIG.twitchIntegration.refreshToken = ((TwitchIntegrationRefreshTokenEvent) event).getRefreshToken();
		AutoConfig.getConfigHolder(TWASConfig.class).save();
	}
);
```

***

## Start and Stop the Integration
To start using your integration instance it is recommended to start it in a new thread:
```java
Thread t = new Thread(() -> twitch.start());
t.setDaemon(true);
t.start();
```

And, the same way for stopping the integration:
```java
Thread t = new Thread(() -> twitch.stop());
t.setDaemon(true);
t.start();
```

`ApiIntegration` and `TwitchIntegrationImpl`, as a derivative, are a thread-safe. The method `.start()` will block the thread for a few moments due to some http requests, so it is important to start and stop the instance in the thread that is not a part of Minecraft.

For example, that's the way I prefer starting integration. It might be not suitable for you, so make it as you need:
```java
ClientPlayConnectionEvents.JOIN.register(
	(handler, sender, client) -> {
		Thread t = new Thread(() -> twitch.start());
		t.setDaemon(true);
		t.start();
	}
);

ClientPlayConnectionEvents.DISCONNECT.register(
	(handler, sender, client) -> {
		Thread t = new Thread(() -> twitch.stop());
		t.setDaemon(true);
		t.start();
	}
);
```