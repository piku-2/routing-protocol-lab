# routing-protocol-lab

ContainerlabとFRRouting（FRR）で、OSPFv2のリンクコストによる経路選択と、BGP-4の経路広告・撤回・ポリシーによる経路選択を比較する。各実験で、プロトコルが把握している候補と、FRRのIP経路表に登録された経路を照合する。

## 実験環境

Linux上でGit、Docker、Containerlabを使用する。3つのトポロジーはFRRイメージ `quay.io/frrouting/frr:containerlab-10.7.1` を指定し、各ルータの `startup-config` を読み込む。OSPFを起動し直した際の記録ではContainerlab `0.83.0` を使用した。以下は `sudo` を使う環境で、リポジトリのルートから実験する例。

```sh
git clone https://github.com/piku-2/routing-protocol-lab.git
cd routing-protocol-lab
```

設定を編集した後に既存ラボを作り直す場合は、対象の `deploy` に `--reconfigure` を付ける。ラボが再作成されるため、必要なログは生成ディレクトリの外へ保存しておく。

## 1. OSPFv2 — 通常時、R2–R3間の障害、復旧

**目的**　R1からR2のループバック `10.255.2.2/32` への経路が、R2–R3リンクの停止・復旧に応じてどう変わるかを確認する。

**構成**　[ospf.clab.yml](ospf/ospf.clab.yml) と [R1](ospf/r1.conf)・[R2](ospf/r2.conf)・[R3](ospf/r3.conf) の設定を使用する。ルータIDは順に `1.1.1.1`、`2.2.2.2`、`3.3.3.3`。全リンクはエリア `0.0.0.0` のポイントツーポイントで、コストは両方向で同じ値を設定した。

```text
R1 -------- 10 -------- R2 (lo: 10.255.2.2/32)
  \                     /
   3                   2
    \                 /
             R3
```

| リンク | IPv4サブネット | インターフェースとIPアドレス | コスト |
| --- | --- | --- | ---: |
| R1–R2 | `10.0.12.0/30` | R1 `eth1` `10.0.12.1` ↔ R2 `eth1` `10.0.12.2` | 10 |
| R1–R3 | `10.0.13.0/30` | R1 `eth2` `10.0.13.1` ↔ R3 `eth1` `10.0.13.2` | 3 |
| R2–R3 | `10.0.23.0/30` | R2 `eth2` `10.0.23.2` ↔ R3 `eth2` `10.0.23.1` | 2 |

### 手順と追加採取

次のブロックは段階ごとに実行する。`ospf_state` はR1の隣接状態・LSDB・両経路表と、切断端点R2の隣接状態・リンク状態をまとめる。起動後はR1から見た両隣接が `Full/-`、対象経路が `Installed` になるまで再照会する。

```sh
sudo containerlab deploy -t ospf/ospf.clab.yml
mkdir -p ospf/results

ospf_state() {
    date -u '+%Y-%m-%dT%H:%M:%SZ'
    sudo docker exec clab-ospf-test-r1 vtysh \
        -c 'show ip ospf neighbor' \
        -c 'show ip ospf database router' \
        -c 'show ip ospf route' \
        -c 'show ip route 10.255.2.2/32'
    sudo docker exec clab-ospf-test-r2 ip link show dev eth2
    sudo docker exec clab-ospf-test-r2 vtysh -c 'show ip ospf neighbor'
}

ospf_state
```

```sh
# 通常時を保存してから、R2–R3のR2側を停止する
ospf_state > ospf/results/ospf-before.txt 2>&1
sudo docker exec clab-ospf-test-r2 ip link set dev eth2 down
# R2から見たR3隣接の消失と、R1の直結経路への切替を確認して保存する
ospf_state
ospf_state > ospf/results/ospf-down.txt 2>&1
```

```sh
sudo docker exec clab-ospf-test-r2 ip link set dev eth2 up
# R2から見たR3隣接のFullと、R1のR3経由への復帰を確認して保存する
ospf_state
ospf_state > ospf/results/ospf-restored.txt 2>&1
sudo containerlab destroy -t ospf/ospf.clab.yml
```

### 結果と考察

| 状態 | R1から `10.255.2.2/32` への経路 | 根拠 |
| --- | --- | --- |
| 通常時 | コスト `5`、次ホップ `10.0.13.2`（R3、`eth2`）、`Installed`。R1から見てR2・R3ともに `Full/-` | GitHub保存済み。[隣接](ospf/results/ospf-neighbors.txt)・[LSDB](ospf/results/ospf-lsdb.txt)・[OSPF経路表](ospf/results/ospf-routes.txt)・[IP経路表](ospf/results/ospf-selected-route.txt) |
| R2–R3切断後 | R1の経路コストが `5 → 10` に変化したと実験の会話で報告。構成から導かれる切替先は `10.0.12.2`（R2、`eth1`） | 会話の引き継ぎ記録。障害時のCLI出力はGitHub未保存 |
| R2–R3復旧後 | 両端の隣接が再確立し、R1の経路がコスト `5`、次ホップ `10.0.13.2` に戻る見込み | 構成と通常時ログに基づく予測。復旧時のCLI出力はGitHub未保存 |

通常時のRouter-LSAでは、R2のループバックがメトリック `0` のスタブとして記載されている。このためR1の計算では `R1 → R3 → R2` が `3 + 2 + 0 = 5`、`R1 → R2` が `10 + 0 = 10` となる。R2–R3が切れると前者が使えなくなり、直結のR2経由が残る。R1自身のリンクは操作していないので、障害リンクの隣接状態は端点でも観測する。

別の起動直後の出力が会話に残っている。R1から見たR2は `Init/-`、R3は `Full/-` で、宛先への照会結果は `% Network not in table` だった。後の再照会では両隣接が `Full/-` になり、コスト `5` が `Installed` になった。採取間隔から収束時間は確定できない。

## 2. BGP-4 — 経路広告、R2–R3間の障害、復旧

**目的**　AS 300のプレフィックスがAS 200を経由してAS 100へ伝わる過程と、唯一の経路が失われた場合の撤回・復旧を確認する。

**構成**　[bgp.clab.yml](bgp/bgp.clab.yml) と [R1](bgp/r1.conf)・[R2](bgp/r2.conf)・[R3](bgp/r3.conf) の設定を使用する。各リンクはeBGP。R3は `lo` の `203.0.113.1/24` をもとに `network 203.0.113.0/24` で広告する。

```text
R1 (AS 100) ---------- R2 (AS 200) ---------- R3 (AS 300)
       10.0.12.0/30            10.0.23.0/30    lo: 203.0.113.1/24
```

| リンク | インターフェースとIPアドレス |
| --- | --- |
| R1–R2 | R1 `eth1` `10.0.12.1` ↔ R2 `eth1` `10.0.12.2` |
| R2–R3 | R2 `eth2` `10.0.23.1` ↔ R3 `eth1` `10.0.23.2` |

### 手順と追加採取

R2のサマリーで両ピアが確立し、R1で対象経路が登録されるまで再照会する。R2で表示される `State/PfxRcd` の数値は、確立済みピアから受け取ったプレフィックス数を表す。

```sh
sudo containerlab deploy -t bgp/bgp.clab.yml
mkdir -p bgp/results

bgp_state() {
    date -u '+%Y-%m-%dT%H:%M:%SZ'
    sudo docker exec clab-bgp-test-r2 ip link show dev eth2
    sudo docker exec clab-bgp-test-r2 vtysh -c 'show bgp ipv4 unicast summary'
    sudo docker exec clab-bgp-test-r1 vtysh \
        -c 'show bgp ipv4 unicast 203.0.113.0/24' \
        -c 'show ip route 203.0.113.0/24'
}

bgp_state
```

```sh
# 通常時を保存してから、R2–R3のR2側を停止する
bgp_state > bgp/results/bgp-before.txt 2>&1
sudo docker exec clab-bgp-test-r2 ip link set dev eth2 down
# R2–R3セッションの停止と、R1での対象経路の消失を確認して保存する
bgp_state
bgp_state > bgp/results/bgp-down.txt 2>&1
```

```sh
sudo docker exec clab-bgp-test-r2 ip link set dev eth2 up
# R2–R3セッションの再確立と、R1での経路の再登録を確認する
bgp_state
bgp_state > bgp/results/bgp-after-retest.txt 2>&1
sudo containerlab destroy -t bgp/bgp.clab.yml
```

### 結果と考察

| 状態 | R1から `203.0.113.0/24` への経路 | 根拠 |
| --- | --- | --- |
| 通常時 | AS_PATH `200 300`、次ホップ `10.0.12.2`（R2、`eth1`）を想定 | 構成に基づく期待値。切断前の独立したログはGitHub未保存 |
| R2–R3切断後 | R2がR3からの経路を失い、R1に対して撤回する。代替経路がないため、R1のBGP表とIP経路表から対象経路が消える見込み | 構成とBGPの動作に基づく予測。障害中のCLI出力はGitHub未保存 |
| R2–R3復旧後 | R2のサマリーでR1・R3とのセッションが確立、R3から1プレフィックスを受信。R1では AS_PATH `200 300` を選択し、次ホップ `10.0.12.2`（`eth1`）を `Installed` | GitHub保存済み。[R2サマリー](bgp/results/bgp-summary-restored.txt)・[R1 BGP表](bgp/results/bgp-restored.txt)・[R1 IP経路表](bgp/results/route-restored.txt) |

R1のAS_PATH `200 300` は、R3が起点の経路をR2から受け取ったことを示す。R2–R3が停止した場合、R1–R2のセッションが残っていても、R2はR3に由来する経路をR1に提供できなくなる。復旧ログでは経路が登録された状態を確認できる。障害中の経路消失やUPDATEに載った撤回は、別途採取して検証する項目になる。

## 3. BGP-4 — LOCAL_PREFで経路選択を変える

**目的**　R1が同じプレフィックスを2経路から受信したとき、R2からの受信経路に高いLOCAL_PREFを付けることで、AS_PATHが長い経路を優先できることを確認する。

**構成**　[bgp-policy.clab.yml](bgp-policy/bgp-policy.clab.yml) と [R1](bgp-policy/r1.conf)・[R2](bgp-policy/r2.conf)・[R3](bgp-policy/r3.conf) の設定を使用する。直列のBGP実験に、R1 `eth2` `10.0.13.1/30` ↔ R3 `eth2` `10.0.13.2/30` のeBGPリンクを加える。R1はR2から受信する経路に `route-map PREFER-R2 in` を適用し、LOCAL_PREFを `200` にする。

```text
R1 (AS 100) ---------- R2 (AS 200) ---------- R3 (AS 300)
     └---------------- 10.0.13.0/30 ---------------┘
```

### 手順と結果

```sh
sudo containerlab deploy -t bgp-policy/bgp-policy.clab.yml

policy_state() {
    date -u '+%Y-%m-%dT%H:%M:%SZ'
    sudo docker exec clab-bgp-policy-r1 vtysh \
        -c 'show bgp ipv4 unicast summary' \
        -c 'show bgp ipv4 unicast 203.0.113.0/24' \
        -c 'show ip route 203.0.113.0/24'
}

policy_state
```

R1は両ピアから1プレフィックスずつ受信した。対象の2候補は以下のとおり。FRRのIP経路表でもR2経由が `Installed` になっている。[BGPサマリー](bgp-policy/results/bgp-summary.txt)・[BGP表](bgp-policy/results/bgp-localpref.txt)・[IP経路表](bgp-policy/results/route-localpref.txt)

| R1の受信経路 | AS_PATH | 保存ログの `LocPrf` | BGP表の結果 |
| --- | --- | --- | --- |
| `10.0.12.2`（R2経由） | `200 300` | `200` | `*>`（有効・最良） |
| `10.0.13.2`（R3直結） | `300` | 空欄（表のヘッダーに `Default local pref 100`） | `*`（有効） |

**考察**　RFC 4271 §5.1.5では高いLOCAL_PREFを優先し、通常のeBGPピアへこの属性を送らない。今回の `200` はR1の受信ポリシーで付けた値。FRRの比較順では、同じWeight `0` の受信経路ではLOCAL_PREFがAS_PATH長の比較に先行するため、観測したR2経由の選択と整合する。

### ポリシーなしとの比較を追加採取する

同じ三角形のまま受信ポリシーの適用だけを外し、経路を再評価する。両候補が揃えば、LOCAL_PREFが同じ条件ではAS_PATHが短いR3直結が選ばれる見込み。ポリシーを戻した時点まで採取すると、2経路が有効な状態での選択差を比較できる。ポリシーなしの比較ログはGitHub未保存。

```sh
mkdir -p bgp-policy/results
sudo docker exec clab-bgp-policy-r1 vtysh \
    -c 'configure terminal' -c 'router bgp 100' -c 'address-family ipv4 unicast' \
    -c 'no neighbor 10.0.12.2 route-map PREFER-R2 in'
sudo docker exec clab-bgp-policy-r1 vtysh -c 'clear bgp ipv4 unicast 10.0.12.2 in'
# 2候補と最良経路を再照会してから保存する
policy_state
policy_state > bgp-policy/results/policy-off.txt 2>&1

sudo docker exec clab-bgp-policy-r1 vtysh \
    -c 'configure terminal' -c 'router bgp 100' -c 'address-family ipv4 unicast' \
    -c 'neighbor 10.0.12.2 route-map PREFER-R2 in'
sudo docker exec clab-bgp-policy-r1 vtysh -c 'clear bgp ipv4 unicast 10.0.12.2 in'
# 2候補と最良経路を再照会してから保存する
policy_state
policy_state > bgp-policy/results/policy-on.txt 2>&1
sudo containerlab destroy -t bgp-policy/bgp-policy.clab.yml
```

## 観測範囲

追加採取のブロックは再実験用で、そこで指定したファイルは既存の保存ログとは別。状態が変わるまで照会を繰り返し、コマンドエラーがないことを確認してから結果を保存する。保存済みの資料はCLIで取得したルーティング状態であり、パケットキャプチャ、収束時間、通信断の長さは未記録。`Up/Down` や `Last update` は照会時点での経過時間を示す。

## 参考文献

- [RFC 2328 — OSPF Version 2](https://www.rfc-editor.org/rfc/rfc2328.html) — §10 隣接状態、§12.4.1 Router-LSA、§16.1 最短経路計算
- [RFC 4271 — A Border Gateway Protocol 4 (BGP-4)](https://www.rfc-editor.org/rfc/rfc4271.html) — §3.1 経路広告と撤回、§4.3 UPDATE、§5.1 経路属性、§8 セッション状態、§9.1 経路選択
- [FRRouting 10.7 — OSPFv2](https://docs.frrouting.org/en/stable-10.7/ospfd.html) — インターフェース設定と観測コマンド
- [FRRouting 10.7 — BGP](https://docs.frrouting.org/en/stable-10.7/bgp.html) — FRRの経路比較順、受信ポリシーと経路の再評価
- [Containerlab — FRRouting](https://containerlab.dev/manual/kinds/frr/) — 起動設定とデーモン
- [Containerlab — deploy](https://containerlab.dev/cmd/deploy/) — ラボの起動と再作成
