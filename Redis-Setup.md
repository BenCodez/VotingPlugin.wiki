Experimental support for redis. Contact me if you are testing this.

Primary server/main proxy needs to be set as primary server (by enabling option). This server will handle adding totals and such and forward the vote to the other proxies.

Each sub proxy needs a host/port and needs to be set in the primary proxy under RedisServers.

Each sub proxy will be setup with pluginmessaing.

You also need to have the same secretkey.key file across all proxies (copy/paste from one server after it generates)

    # ----------------------------
    # Redis setup
    # Experimental
    # Primary server for redis needs votifier
    # Set socket host on each proxy and redissockets on primary redis only
    # All servers on pluginmessaging
    # ----------------------------

    # Support for redis
    # experimental
    RedisSupport: false

    # Enable on primary server with votifier
    PrimaryServer: false

    RedisSocketHost:
      Host: 0.0.0.0
      Port: 1234

    RedisServers:
      secondproxy:
        Host: 0.0.0.0
        Port: 1235