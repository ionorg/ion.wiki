<h1>ATTENTION: The wiki content has moved to the <a href="https://github.com/pion/ion/">README</a> and the <a href="https://github.com/pion/docs">docs/</a> folder (because it's easier for the community to contribute). Please update your bookmarks, this wiki is deprecated.</h1>

## Platform SDK Support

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

## Endpoint to Endpoint Compatibility
### Browser to Browser

| Codec | chrome<=>chrome | chrome<=>firefox | firefox<=>firefox |
| :---: | :---:| :----: | :----: |
| H264| :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| VP8| :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| VP9| :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |

### Browser to Mobile

| Codec | chrome<=>ios | firefox<=>ios |chrome<=>android | firefox<=>android |
| :---: | :-----: | :-----: | :-----: | :-----: |
| H264 | :heavy_check_mark: | :heavy_check_mark:|
| VP8| :heavy_check_mark: | :heavy_check_mark: |
| VP9| :x:                | :x:                |

### Mobile to Mobile

| Codec | ios<=>ios | ios<=>android | android<=>android |
| :---: | :-----: | :-----: | :-----: |
| H264 | 
| VP8|
| VP9|
