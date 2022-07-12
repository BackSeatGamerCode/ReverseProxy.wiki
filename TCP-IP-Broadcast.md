The TCP/IP Broadcast mode is the recommended mode to use. It allows for the fastest response time and is easy to configure in most languages.

To start, you will need to create a TCP/IP socket server. The proxy will send a TCP/IP request to your server whenever a new reward is redeemed.

By default, the proxy will use port `29175`. It is strongly recommended to use this port for consistency.

Messages can be variable length, but will always end with the line terminator (`\n`). When a request is sent by the proxy, a response is expected. The response can be anything at all (provided it is less than 1024 bytes). In all official SDKs, the response is simply the line terminator (`\n`).

The exact format depends on the format selected. You should let your users know what format your application is using to avoid issues. The recommended format is JSON, however CSV and XML are supported. For more information on the data and formats, please refer to the [Formats Section](https://github.com/BackSeatGamerCode/ReverseProxy#formats) of the ReverseProxy docs.