# DonationAlerts

## Donation Alerts with SocketIO

> Note: this is the recommended way to use donationalerts.com integration, although the underlaying api is not officially documented nor supported by the 
donationalerts.com developers. But this method is much simplier, generally faster and notifies about more events (i.e. from boosty.com). The api that is used here was directly taken from donationalerts javascript widget and reconstructed with java code.
***
### Initialization
To initialize an instance of the DonationAlertsIntegration implementation, we will need to create an `ApiConfig` instance.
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

Finally, for `DonationAlertsIntegrationImpl` you will need to write something like this:
```java
ApiConfig.Builder configBuilder = new ApiConfig.Builder();
configBuilder
	.withApiName("Donation-Alerts-API")
	.withAuthParam("token", "Your actual widget token goes here")
	.withErrorHandler(
		(ex, context) -> {
			LOGGER.error("{}", ex.toString());
			if (Minecraft.getInstance().player != null) {
				Minecraft.getInstance().execute(
					() -> Minecraft.getInstance().player.displayClientMessage(
						Component.literal("§cDonationAlerts error: " + ex), false)
				);
			}
		}
	)
```

As you can see, there is no need to refresh the token, enable events nor to supply any API configuratins - that's why this method is preferable :)

All possible events are enabled on the start - they do not add any overhead, and are simply skipped if they are not listened for. This is due to the internal usage of widget API.

Config is ready to be used now, so you should create an instance of `DonationAlertsIntegrationImpl` like that:
```java
DonationAlertsIntegrationImpl donationAlerts = new DonationAlertsIntegrationImpl(configBuilder.build());
```

***

### Subscriptions
Subscription is pretty easy, so I will show a few examples for a donation and a boosty sub.

To subscribe to an event, write this:
```java
donationAlerts.subscribe(
	DonationAlertsEventTypes.getInstance().DONATION,
	(event) -> {
		String nickname = ((DonationAlertsDonationEvent) event).getUsername();
		String message = ((DonationAlertsDonationEvent) event).getMessage();
		double amount = ((DonationAlertsDonationEvent) event).getAmount();
		String currency = ((DonationAlertsDonationEvent) event).getCurrency();
		// log all donations
		LOGGER.info("{} donated {} {} and said: \"{}\"", nickname, amount, currency, message);
	}
);
```
Here, `event` is an instance of `DonationAlertsEvent` that derives from `ApiEvent` class. But, when `DonationAlertsIntegrationImpl` publishes an event, it does such with a corresponding class that derives from `DonationAlertsEvent`, so, knowing what event you are subscribing to, you can safely cast `event` to the corresponding class, i.e. `DonationAlertsDonationEvent` (messy name, I know :p).

Another example:
```java
donationAlerts.subscribe(
	DonationAlertsEventTypes.getInstance().BOOSTY_SUBSCRIBER,
	event -> {
		String nickname = ((DonationAlertsBoostySubscriberEvent) event).getUsername();
		String level = ((DonationAlertsBoostySubscriberEvent) event).getLevelName();
		int period = ((DonationAlertsBoostySubscriberEvent) event).getPeriod();
		boolean isFirstTime = ((DonationAlertsBoostySubscriberEvent) event).isFirstSub();
		// log all boosty subscribers
		LOGGER.info("{} subbed with \"{}\" tier for {} months (first time? {})", nickname, level, period, isFirstTime);
	}
);
```

> Note: `VKPLAY_SUBSCRIPTION_RECURRENT_PAY`, `VKPLAY_SUBSCRIPTION_ACCEPTATION` and `VKPLAY_SUBSCRIPTION_PURCHASE` are all boosty.com events. The naming uses `VKPLAY` prefix due to the internal naming in widget API. Perhaps this is due to the underlaying connection between vk.com and boosty.com, but this is out of my scope.

## Donation Alerts with Centrifugo

> Note: the developers of donationalerts.com advise to use this method of real-time notification delivery. This is the "intended way", but it lacks a lot of functionallity and is generally harder to use. I recommend to use the simplier "community way" that was shown earlier.

***
### Initialization
Initialization of the DonationAlertsCentrifugoIntegration implementation instance is very similar in structure to the socketIO version:

```java
ApiConfig.Builder configBuilder = new ApiConfig.Builder();
configBuilder
	.withApiName("Donation-Alerts-API")
	.withAuthParam("token", "Your actual widget token goes here")
	.withErrorHandler(
		(ex, context) -> {
			LOGGER.error("{}", ex.toString());
			if (Minecraft.getInstance().player != null) {
				Minecraft.getInstance().execute(
					() -> Minecraft.getInstance().player.displayClientMessage(
						Component.literal("§cDonationAlerts error: " + ex), false)
				);
			}
		}
	)
```

You can configure the `api_url`, `wss_url` and `sub_url` with `.withApiParam(key, value)` if default values will ever be changed by donationalerts.com developers.

Default values:
* `api_url = https://www.donationalerts.com/api/v1`
* `wss_url = wss://centrifugo.donationalerts.com/connection/websocket`
* `api_url = /centrifuge/subscribe`

Config is ready to be used now, so you should create an instance of `DonationAlertsIntegrationImpl` like that:
```java
DonationAlertsCentrifugoIntegrationImpl donationAlerts = new DonationAlertsCentrifugoIntegrationImpl(configBuilder.build());
```

### Subscriptions
Subscription is the same, but the amount of possible events differs.
The centrifugo can only notify about a `Donation`, when you hit a `Goal` and when the `Poll` ends.

To subscribe to an event, write this:
```java
donationAlerts.subscribe(
	DonationAlertsCentrifugoEventTypes.getInstance().DONATION,
	(event) -> {
		String nickname = ((DonationAlertsDonationEvent) event).getUsername();
		String message = ((DonationAlertsDonationEvent) event).getMessage();
		double amount = ((DonationAlertsDonationEvent) event).getAmount();
		String currency = ((DonationAlertsDonationEvent) event).getCurrency();
		// log all donations
		LOGGER.info("{} donated {} {} and said: \"{}\"", nickname, amount, currency, message);
	}
);
```

Do not confuse `centrifugo.event.DonationAlertsDonationEvent` and `socketio.event.DonationAlertsDonationEvent`. They are similar in structure, but lay in different packages and inherit from different parents.

Another example:
```java
donationAlerts.subscribe(
	DonationAlertsEventTypes.getInstance().BOOSTY_SUBSCRIBER,
	event -> {
		String nickname = ((DonationAlertsBoostySubscriberEvent) event).getUsername();
		String level = ((DonationAlertsBoostySubscriberEvent) event).getLevelName();
		int period = ((DonationAlertsBoostySubscriberEvent) event).getPeriod();
		boolean isFirstTime = ((DonationAlertsBoostySubscriberEvent) event).isFirstSub();
		// log all boosty subscribers
		LOGGER.info("{} subbed with \"{}\" tier for {} months (first time? {})", nickname, level, period, isFirstTime);
	}
);
```
***
## Start and Stop the Integration
To start using your integration instance it is recommended to start it in a new thread:
```java
Thread t = new Thread(() -> donationAlerts.start());
t.setDaemon(true);
t.start();
```

And, the same way for stopping the integration:
```java
Thread t = new Thread(() -> donationAlerts.stop());
t.setDaemon(true);
t.start();
```

`ApiIntegration`, `DonationAlertsIntegrationImpl` and `DonationAlertsCentrifugoIntegrationImpl`, as derivatives, are thread-safe. The method `.start()` will block the thread for a few moments due to some http requests, so it is important to start and stop the instance in the thread that is not a part of Minecraft.

For example, that's the way I prefer starting integration. It might be not suitable for you, so make it as you need:
```java
ClientPlayConnectionEvents.JOIN.register(
	(handler, sender, client) -> {
		Thread t = new Thread(() -> donationAlerts.start());
		t.setDaemon(true);
		t.start();
	}
);

ClientPlayConnectionEvents.DISCONNECT.register(
	(handler, sender, client) -> {
		Thread t = new Thread(() -> donationAlerts.stop());
		t.setDaemon(true);
		t.start();
	}
);
```

# DonateX

To ease the development process for most mods I decided to create a few `ApiIntegration` implementations bundled with the lib itself.

> See also the [Donation Alerts integration](Using-Existing-Implemetations-‐-Donation-Alerts).

This page explains the usage of `DonateX`.

`DonateXIntegrationImpl` receives new donations (`DonationCreated`) from the public DonateX SignalR hub. The implementation ships with IntegrationAPI builds that include DonateX support. It opens an outbound connection to DonateX, so it needs no public webhook URL.

## Configure and subscribe

In the DonateX dashboard, open **Settings → API and access** and copy the external token. An OAuth access token with the `donations.subscribe` scope also works. Pass the token as the `accessToken` auth parameter. Store it outside source control. See [DonateX authentication](https://donatex.gg/api-docs/authentication).

```java
import justs_js.integrationapi.api.ApiConfig;
import justs_js.integrationapi.impl.donatex.signalr.DonateXIntegrationImpl;
import justs_js.integrationapi.impl.donatex.signalr.event.DonateXDonationEvent;
```

```java
ApiConfig config = new ApiConfig.Builder()
    .withApiName("DonateX")
    .withAuthParam("accessToken", System.getenv("DONATEX_TOKEN"))
    .enableEvent(DonateXDonationEvent.class)
    .build();

DonateXIntegrationImpl donateX = new DonateXIntegrationImpl(config);
donateX.subscribe(DonateXDonationEvent.class, event -> {
    if (!event.isTest() && !event.isPotentiallyUnsafe()) {
        LOGGER.info("Donation {}: {} {}", event.getId(),
            event.getAmount(), event.getCurrency());
    }
});
```

`getAmount()` and `getAmountInRub()` return `BigDecimal`. Use `getCreatedAt()` for the timestamp supplied by DonateX and `getRawData()` for additional fields. DonateX sends test donations through the same event. Consumers granting rewards can use `getId()` as an idempotency key.

## Lifecycle

Call `donateX.start()` on a background thread. It waits for the SignalR handshake and returns `false` on failure. The configured `ApiConfig` error handler receives connection errors. Call `donateX.stop()` when you are finished. Callbacks run on IntegrationAPI's callback thread. Schedule changes to Minecraft state on its game thread.

After an established session disconnects, the integration retries with backoff. If DonateX rejects the token during reconnect, stop the integration and create an instance with a valid token. DonateX's realtime stream does not replay donations missed during downtime. Use the [donations API](https://donatex.gg/api-docs/donations) if you need to reconcile missed events.

See the [DonateX realtime API](https://donatex.gg/api-docs/realtime) for the full payload.
