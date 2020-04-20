# Feature
## Client Side
<details>
  <summary>Platform Support</summary>

  - [x] Android
    - [x] Flutter SDK
    - [ ] Native SDK
  - [x] iOS
    - [x] Flutter SDK
    - [ ] Native SDK
  - [x] PC Web
    - [x] JS SDK
      - [x] Chrome 
      - [x] Firefox
    - [x] Flutter SDK

</details>

## Service Side
<details>
  <summary>Distributed System</summary>

  - [x] Service Registration and Discovery - ETCD
  - [x] Auto Scale
    - [x] Docker
    - [x] K8S - *WIP*
  - [x] MQ - NATS
    - [x] RPC
    - [x] Broadcast
</details>
<details>
  <summary>Decoupling Nodes</summary>

  - [x] BIZ - Signal and business logic server 
  - [x] ISLB - Dispatch and control server
  - [x] SFU - Selective Forward Unit
  - [x] AVP - Audio and video process server - *WIP*
</details>
<details>
  <summary>Popular Media Stack</summary>

  - [x] SFU
    - [x] Router
    - [x] Plugin
      - [x] JitterBuffer
        - [x] Nack
        - [x] PLI
        - [x] Lite-REMB
        - [x] Transport-CC(WIP)
    - [x] Transport
      - [x] WebRTCTransport
      - [x] RTPTransport (over KCP)
  - [x] AVP
    - [x] Record Webm - *WIP*
    - [x] OpenCV - *WIP*
</details>
<details>
  <summary>High Performance</summary>

  - [x] 1K Peers
  - [x] Low latency < 500ms
</details>
<details>
  <summary>Auto scale and Loadbalance</summary>
  
  - [x] Auto scale - *WIP*
  - [x] Auto banlance - *WIP*
  - [x] Relay logic - *WIP*
</details>

