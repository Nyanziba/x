# stream

有界の `Queue` と `Deferred` / `Task` の上に載せる，ストリーム向けの小さな層．背圧はキューの容量，終わりは `Queue.close` で表す．

`resume` を蓄えてスケジューラを自前で書くことはしない（待ちは Queue / Deferred / Task に任せる）．

```emela
import Stream
import Std.Queue.{Queue}
import Std.Task.{Task}

xs = with q = Queue(capacity: 4) {
  with tasks = Task.Group {
    tasks.start(|| {
      [1, 2, 3].each(|x| q.offer(x))
      q.close()
    })
    Stream.collect(q)
  }
}
```

## 何があるか

| もの | 役割 |
|---|---|
| `collect` | 閉じるまで値を集める |
| `foreach` | 閉じるまで各値に関数を適用する（関数は suspend してよい） |
| `pipe` | 一方のキューから他方へ移し，元が閉じたら先も閉じる |

イベントの送受信そのものは `Queue.offer` / `Queue.take`（と `Task.Group`）で書く．
