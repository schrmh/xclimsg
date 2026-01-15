# xclimsg
send ewmh ClientMessage to x11 window from command line

Currently only `_WM_NET_STATE` message type is supported - see http://standards.freedesktop.org/wm-spec/wm-spec-1.3.html#idm140130317598336

Building (Node.js 18+):
```
yarn install --no-lockfile
pkg . --targets node18-linux-x64 --output xclimsg
```


Example:

```
> xclimsg --wid 6291469 --type _NET_WM_STATE --action toggle --prop1 _NET_WM_STATE_MAXIMIZED_VERT
```
