To ease the development process for most mods I decided to create a few `ApiIntegration` implementations bundled with the lib itself.

> Right now there are two built-in implementation, for [twitch.tv](https://twitch.tv) and [donationalerts.com](https://www.donationalerts.com)

This page explains the usage of `TwitchIntegration`.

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

`ApiIntegration` and `TwitchIntegrationImpl`, as a derivative, are thread-safe. The method `.start()` will block the thread for a few moments due to some http requests, so it is important to start and stop the instance in the thread that is not a part of Minecraft.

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

***
## Custom Events
There is a huge chance that the existing built-in events might not be enough for your case. If that is true, you can create your own event class.

You will need to create a class that extends abstract "main" event. For Twitch implementation this is `TwitchEvent.class`:
```java
public class MyExampleTwitchEvent extends TwitchEvent {
	public MyExampleTwitchEvent(String eventId, String apiName, JsonObject rawData) {
		super(eventId, apiName, rawData);
	}
}
```
Now, what event would you like to do? You have to get it from [Subscription Types](https://dev.twitch.tv/docs/eventsub/eventsub-subscription-types/) page on dev.twitch.tv.
For example, let's use `channel.raid` [event](https://dev.twitch.tv/docs/eventsub/eventsub-subscription-types/#channelraid).
In the documentation you can see Channel Raid Notification Example:
```json
{
    "subscription": {
        "id": "f1c2a387-161a-49f9-a165-0f21d7a4e1c4",
        "type": "channel.raid",
        "version": "1",
        "status": "enabled",
        "cost": 0,
        "condition": {
            "to_broadcaster_user_id": "1337"
        },
         "transport": {
            "method": "webhook",
            "callback": "https://example.com/webhooks/callback"
        },
        "created_at": "2019-11-16T10:11:12.634234626Z"
    },
    "event": {
        "from_broadcaster_user_id": "1234",
        "from_broadcaster_user_login": "cool_user",
        "from_broadcaster_user_name": "Cool_User",
        "to_broadcaster_user_id": "1337",
        "to_broadcaster_user_login": "cooler_user",
        "to_broadcaster_user_name": "Cooler_User",
        "viewers": 9001
    }
}
```
We are interested in `"event"` object. This is the object that IntegrationAPI will parse into our class.
Let's start with one field, `"viewers"`.

Parsing is quite intuitive!
Just create a `private final` field with a name you want to use (it's preferable that the name for a field does represent what it contains), then populate this field in construction method. Don't forget to make a getter for your field!
```java
public class MyExampleTwitchEvent extends TwitchEvent {

	private final int viewers;

	public MyExampleTwitchEvent(String eventId, String apiName, JsonObject rawData) {
		super(eventId, apiName, rawData);

		this.viewers = rawData.get("viewers").getAsInt();
	}

	public int getViewers() {
		return viewers;
	}
}
```

You might not need every field for your case, but just for the example we will parse everything that is offered to us.
```java
public class MyExampleTwitchEvent extends TwitchEvent {

	private final String fromBroadcasterUserId;
	private final String fromBroadcasterUserLogin;
	private final String fromBroadcasterUserName;
	private final String toBroadcasterUserId;
	private final String toBroadcasterUserLogin;
	private final String toBroadcasterUserName;
	private final int viewers;

	public MyExampleTwitchEvent(String eventId, String apiName, JsonObject rawData) {
		super(eventId, apiName, rawData);

		this.fromBroadcasterUserId = rawData.get("from_broadcaster_user_id").getAsString();
		this.fromBroadcasterUserLogin = rawData.get("from_broadcaster_user_login").getAsString();
		this.fromBroadcasterUserName = rawData.get("from_broadcaster_user_name").getAsString();
		this.toBroadcasterUserId = rawData.get("to_broadcaster_user_id").getAsString();
		this.toBroadcasterUserLogin = rawData.get("to_broadcaster_user_login").getAsString();
		this.toBroadcasterUserName = rawData.get("to_broadcaster_user_name").getAsString();
		this.viewers = rawData.get("viewers").getAsInt();
	}

	public String getFromBroadcasterUserId() { return fromBroadcasterUserId; }
	public String getFromBroadcasterUserLogin() { return fromBroadcasterUserLogin; }
	public String getFromBroadcasterUserName() { return fromBroadcasterUserName; }
	public String getToBroadcasterUserId() { return toBroadcasterUserId; }
	public String getToBroadcasterUserLogin() { return toBroadcasterUserLogin; }
	public String getToBroadcasterUserName() { return toBroadcasterUserName; }
	public int getViewers() { return viewers; }
}
```

Now, we need to register our event, so our integration can actually subscribe to it via internal api.
Use appropriate `EventTypes` class (`TwitchEventTypes` for our example):
```java
public final Class<? extends TwitchEvent> EXAMPLE_TWITCH_RAID_EVENT = TwitchEventTypes.register("channel.raid", MyExampleTwitchEvent.class);
```
You can store that `EXAMPLE_TWITCH_RAID_EVENT` somewhere if you want to use it for subscriptions later.

Our event is ready. Now, we can use it to subscribe with an established integration like that:
```java
twitch.subscribe(
	EXAMPLE_TWITCH_RAID_EVENT, // or, alternatively: TwitchEventTypes.getInstance().get("channel.raid");
	(event) -> {
		String raider = ((MyExampleTwitchEvent) event).getFromBroadcasterUserName();
		int viewersCount = ((MyExampleTwitchEvent) event).getViewers();
        	if (Minecraft.getInstacne().player != null) {
			Minecraft.getInstance().execute(
				() -> Minecraft.getInstance().player.displayClientMessage(
					Component.literal("Thanks to " + raider + " for a raid with " + viewersCount + " viewer(s)!"))
			);
		}
	}
);
```