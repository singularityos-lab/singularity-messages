# Echo, a sample chat service for Messages

Messages loads chat services as plugins. A service is a `Provider` of the
`sinty.messaging` package; each account it finds is a `Channel`, which lists
conversations, returns messages and sends new ones. Messages does the rest:
the window, the local archive, the outbox, notifications with quick reply, the
dock badge and search.

This plugin answers every message you send, which is enough to see every part
of the contract working.

## Build and install

```sh
meson setup build --prefix ~/.local
meson install -C build
```

The plugin lands in `~/.local/lib/singularity/app-plugins/messages/echo`.
Turn it on in Settings, Apps, Messages, and an "Echo" account appears.

## Writing your own service

1. Export `sinty_module_abi`, which returns 1, and `sinty_plugin_register`,
   which makes a `Provider` and gives it to `messaging.OfferProvider`.
2. Give `Provider.Implement` a discover function that returns one `Channel` for
   each account the user has. Services that use an online account added in
   Settings read it from `sinty.AccountsManagerDefault`, and ask it for
   credentials, so your plugin never stores passwords or tokens.
3. Give `NewChannelActions` the three required functions: conversations,
   messages and send.
4. Declare what else the service can do with `SetFeatures` and fill the
   matching actions: attachments (`Upload`, `Download`), replies, editing
   (`Edit`), deleting (`Remove`), reactions (`React`), read markers
   (`MarkRead`) and new conversations (`Start`, `SearchPeople`).
5. Say how news arrive with `SetRealtime`: `Poll` (Messages asks every
   `PollSeconds`), `LongPoll` (fill `Wait`, which returns when the open
   conversation has news) or `Push` (call `EmitIncoming` and
   `EmitConversationsChanged` yourself).
6. Add a `.plugin` file with `X-Singularity-Host=dev.sinty.messages`.
