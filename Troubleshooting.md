## Table of contents

- [BotListHandler is updating the stats twice at startup](#botlisthandler-is-updating-the-stats-twice-at-startup)

### BotListHandler is updating the stats twice at startup

If BotListHandler is updating the stats twice at startup, it's very likely to be caused by Discord sending a `GUILD_DELETE` event for an unavailable guild, so in JDA terms that is the `UnavailableGuildLeaveEvent`, which keeps firing every time you boot up the bot. You can disable updating the stats in unavailable guild events by passing `false` into the `BHLBuilder#setUnavailableEventsEnabled` method.