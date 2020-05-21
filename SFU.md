## Design
* **Node layer** - *service discovery and register*
* **Business layer** - *business protocol: publish unpublish subscribe etc..*
* **RTC layer** - *real-time communication media stack*
  * **Router** - *broadcast rtp to subcriber*
  * **Transport** - *transport*
    * **WebRTCTransport** - *webrtctransport*
    * **RTPTransport** - *rtptransport*
  * **PluginChain** - *a couple of plugin*
    * **Jitterbuffer** - *jitterbutter plugin; BWE(bandwidth estimate)-REMB; Nack; PLI and so on*
      ** *Buffer** - *reorder packet; calc nack and so on*
  * **RTPengine** - *rtp server*
## Flow chart
```
Transport(pub)----->Router--->PluginChain---->Transports(subs)
```

##