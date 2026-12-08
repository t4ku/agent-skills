# 再起動をまたいだ継続と、サイドチャットの片付け

確認日: 2026-12-08（Asia/Tokyo）。CLI は Orca **1.4.296**。再起動も、チャットを閉じる操作もしていない。下の「観察」はプロセスの開始時刻と読み取りコマンドで見たこと。

## 1. 再起動をまたいだ継続（v1.4.291 以上）

出典: [stablyai/orca#56819](https://github.com/stablyai/orca/pull/56819)、[v1.4.291 リリースノート](https://github.com/stablyai/orca/releases/tag/v1.4.291)。

- **確認（PR 本文）**: 以前は、ヘッドレスの `orcad` や `orca serve` を再起動・更新すると、その上のネイティブチャット（構造化チャット）のエージェントが全部止まった。変更後は、POSIX のヘッドレスホストがチャットをホストのターミナルデーモン経由にし、終了時にデーモンへ引き渡すので、動作中・待機中のチャットが再起動をまたいで生き、ホストが戻ると再接続する。
- **確認（PR 本文）**: 「デスクトップの Orca は、以前からターミナルデーモン経由でネイティブチャットを再起動後も生かしている」。つまりこの PR は、その仕組みをヘッドレスに広げたもの。
- **確認**: Windows のヘッドレスホストと WSL 上の `orcad` は対象外。
- **対象になるもの**: ネイティブチャット（`agent list` の `kind: chat`、ワーカーなら handle が `structworker_…` / `orca_session_id:…`）。
- **書かれていないもの（この PR の対象とは読めない）**:
  - ターミナル上のエージェント（`kind: terminal`、handle `term_…`）。
  - `claude -p` / `codex exec` のような一回きりの CLI 実行。Orca のチャットではない。
  - ターミナルデーモンそのものの再起動。公式ドキュメント（terminal ページ、Windows の管理者モードの説明）には、Restart daemon でこのホストのターミナルが終わるとある。
- **観察（あるデスクトップ版ホスト、Orca 1.4.296）**: `orcad` / `orca serve` のプロセスは無い。Orca アプリ本体は 2026-12-08 10:22 起動。それより前（12/5〜12/7）に始まった Claude の stream-json プロセス（チャット）8 本が、ppid 1 の「Orca Agents」デーモンの下で動いていた。アプリ本体の再起動をチャットのプロセスがまたいだ、という状況証拠。どのチャットがボットのものかは特定していない。
- **ハンドル**: 公式の同梱スキルは「ターミナルのハンドルはランタイム単位。Orca の再起動後や `terminal_handle_stale` のときは一覧を取り直し、置き換わったハンドルだけを使う。二重に送らない」と書いている。プロセスが生きていても、ハンドルは変わりうる。

### 起動の形ごとの途切れにくさ

| 起動の形 | アプリ本体の再起動 | 備考 |
|---|---|---|
| Orca bot のチャット（`orchestration send --to bot:<name>`） | デスクトップでは以前から継続。ヘッドレスは 1.4.291 以上で継続 | ボットはオーナーのアカウントで動く。アカウントを分けたい作業には使えない |
| Orca のターミナルで動くワーカー | 継続しやすい（推測。ターミナルは detached なターミナルデーモンの子として動いている） | ハンドルは変わりうる |
| `claude -p` / `codex exec` を Orca のターミナルの中で実行 | ターミナルが生きていれば継続しやすい（推測。未検証） | 終わるとプロセスは消える。途中で落ちたら `claude --resume` などで続きから |
| `claude -p` / `codex exec` を Orca の外のシェルから実行 | Orca の再起動とは関係ない。そのシェルや親が落ちれば止まる（推測） | 権限スキップを避ける今の方式 |

**結論**: デスクトップ版のホストでは、継続のために起動の形を変える必要は小さい。権限スキップフラグを避ける今の起動（`claude -p --allowedTools …`、`codex exec -s read-only`）はそのまま。長い作業で途切れを減らしたいときは、Orca のターミナルの中で動かすか、アカウント分離が要らないなら Orca bot のチャットに任せる。

### 再起動のあとに途切れたときの対応

再起動・更新・デーモンの操作は、利用者の承認なしにしない。下は「もう再起動が起きたあと」の手順。

1. **気づく**
   - 台帳で「作業中」のまま、予定の時刻を過ぎても `worker_done` が来ない。
   - `orca status` の `runtimeId` が前回と違う、または `orca terminal …` が `terminal_handle_stale` を返す。
   - 司令塔ターミナルが見つからない。
2. **確かめる（読み取りだけ）**
   ```sh
   orca --version
   orca status
   orca terminal list --json                      # 司令塔と作業ターミナルのハンドルを取り直す
   orca agent list --json                         # kind（chat / terminal）と state
   orca agent show <orca_session_id> --json
   orca agent read <orca_session_id> --limit 20 --json
   orca orchestration check --from <司令塔ハンドル> --peek --json
   git -C <worktree> status --short
   git -C <worktree> log --oneline -5
   ```
   - チャット: `agent list` / `agent show` に出て、プロセスが生きていれば続いている。`agent read` の `state` が `working` なら、そのターンはまだ終わっていない。
   - ターミナル: `terminal read` で最後の出力を見る。承認プロンプトで止まっていれば `terminal wait --for tui-idle`。
   - 一回きりの CLI: プロセスが残っているかを `ps` で見る。残っていなければ途中で終わっている。
3. **再開する**
   - 生きている: 新しく起動しない。取り直したハンドルで様子を見る。
   - 止まっている: worktree の差分とコミットを見て、どこまで進んだかを確かめる。同じ worktree で続きから再開する（Claude は `--resume <session>`、bot には「続きから」と依頼）。最初からやり直さない。
   - 司令塔のハンドルが変わっていたら、以後の `--from` は新しいハンドルにする。台帳の行を更新する。
4. **記録**: 台帳に「再起動後に確認、継続 / 再開」と日時を書く。

## 2. サイドチャットの引き継ぎと片付け（v1.4.295 以上）

出典: [stablyai/orca#56275](https://github.com/stablyai/orca/pull/56275)、[v1.4.295 リリースノート](https://github.com/stablyai/orca/releases/tag/v1.4.295)。

- **確認（PR 本文）**: 以前は、ボットのサイドチャットを閉じる・削除する・`/new` で置き換えると、動いているワーカーや待ちがそのボットから外れ、Home Chat に届かなくなった。変更後は、そのサイドチャットの動いている Run、未読のワーカーメール、チャットに結びついた自動化を、その人の Home Chat に引き継ぎ、Orca が出す短い引き受け通知を 1 通だけ Home Chat に出す。終わった Run は黙って外す。拒否された削除では何も引き継がない。
- **確認（ソース）**: 通知の送信者は `orca:side-chat`。件名は `Side chat "<題名>" closed`（削除なら `was deleted`）。本文の書き出しは `Side chat "<題名>" (chat:<id>) was closed. Orca handed its custody over to Home Chat, so worker reports, item mail, and linked waits now route here.` 続けて、開いている item、動いているワーカー、引き継いだ待ち・自動化が並ぶ。動いている Run・開いている item・有効な自動化がどれも無ければ、通知は出ない。
- **確認**: CLI でチャットを閉じるコマンドは無い（[stablyai/orca#47183](https://github.com/stablyai/orca/issues/47183)、[stablyai/orca#37143](https://github.com/stablyai/orca/issues/37143)、どちらもオープン）。`orca bot chats` は一覧、`orca bot chats open` はタブで開くだけ。`orca chat` は `rename` だけ。閉じるのは UI か手作業。
- **注意**: 閉じるとそのサイドチャット自身のエージェントは止まる（close のソースは `stopped: true` を返す）。引き継がれるのは、そのチャットが持っていた Run・メール・待ち。
- **観察（2026-12-08）**: `orca bot chats --bot <bot> --all --json` は、閉じたチャットも `closed: true` で出す。あるボットには 11/23〜11/24 に閉じたサイドチャットが多数あった（機能が入る前）。Home Chat の直近の履歴には、引き受け通知は見当たらなかった。閉じて試してはいない。

### 片付けの手順

1. **そもそも増やさない**: ボットへの依頼は、理由がなければ `--chat` を付けず Home Chat に送る。`--chat new` は、依頼ごとに会話を分けたいときだけ使う（`--chat new` は `--type handoff` か `--type question` が要る）。
2. **いつ閉じるか**: そのサイドチャットへの依頼が終わり、結果（`worker_done` か最終の返事）を受け取ったあと。動いている途中では閉じない。閉じるとそのチャット自身は止まる。
3. **誰が閉じるか**: 利用者（オーナー）が Orca の UI で閉じる。ブリッジや CLI からは閉じられない。ブリッジは「閉じてよいサイドチャット」の一覧（ボット名、チャットの題名、終わった根拠）を出して提案するだけ。削除はしない（閉じるだけで足りる）。
4. **どう閉じるか**: Orca の画面で、そのボットのサイドチャットのタブ、またはボットの Chats の一覧から閉じる。正確なボタンの位置は、この日には確かめていない。
5. **引き継がれたことを確かめる**
   ```sh
   orca bot chats --bot <bot> --all --json     # そのサイドチャットが closed: true
   orca agent read orca_session_id:<Home Chat の id> --limit 20 --json   # 引き受け通知があるか
   ```
   - 通知の件名 `Side chat "<題名>" closed` があれば、引き継ぎが済んでいる。
   - 通知が無くても、そのサイドチャットに動いている Run・開いている item・有効な自動化が無ければ正常（通知は出ない）。
   - `orca bot item list` / `item show` は、許可ルールに入るまで確認を取ってから使う。
6. **記録**: 台帳に「サイドチャット <題名> を閉じた（利用者）、引き継ぎ通知あり / なし」と書く。
