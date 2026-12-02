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
