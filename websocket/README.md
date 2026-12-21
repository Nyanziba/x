# websocket

RFC 6455 の WebSocket クライアントを Emela だけで書いたプロトタイプ．フレームの codec，HTTP Upgrade の握手，`ws://` / `wss://`，有界キューによる受信ストリームを持つ．

待ちは `Queue` / `Deferred` / `Task` に任せ，handler が `resume` を蓄えてスケジューラを自前で書くことはしない（emela-lang/emela#1078）．

```emela
import Websocket
import Websocket.{WebSocket, Message, Event}
import Std.Tcp.{SystemTcp}

with SystemTcp, Websocket.SystemTransport {
  Websocket.open("ws://echo.example/chat", || {
    ws <- WebSocket
    ws.send(Message.Text("hi"))
    ws.receive() match {
      Event.Text(s) -> s
      _             -> ""
    }
  })
}
```

テストでは `MockTransport`（`State[MockWorld]`）で外部ネットワークなしに握手とフレーム交換を確かめられる．

## モジュール

| モジュール | 内容 |
|---|---|
| `Frame` | RFC 6455 フレームの encode / decode（断片化含む） |
| `Handshake` | Upgrade 要求の生成と 101 応答の検証（SHA-1 + Base64） |
| `Url` | `ws://` / `wss://` の解釈 |
| `Transport` | バイト列の読み書き（`SystemTransport` が `Std.Tcp`，`MockTransport` がメモリ） |
| `Lib` | `WebSocket` effect と `open` |

受信メッセージは有界 `Queue`（背圧は容量）に載る．同じリポジトリの `stream` パッケージは，そのキューを `collect` / `foreach` / `pipe` する層．Ping には自動で Pong を返し，Close を受けたら応答 Close を書いてストリームを閉じる．

テストでは `preload` / `preload_eof` で次の `connect` が読むバイト列を渡し，外部ネットワークなしで握手とフレーム交換を確かめる．
