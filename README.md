# routing-protocol-lab

## OSPFv2でリンクコストによる経路選択を確認する

Containerlab上にFRRouting（FRR）ルータ3台を配置し、R1からR2のループバックアドレス `10.255.2.2/32` への経路を観測する。R1–R2の直結経路よりもリンクコストの合計が小さいR3経由が選ばれるかを、隣接状態、リンクステートデータベース（LSDB）、OSPFの経路表、FRRのIP経路表で確認する。

## 実験構成

トポロジーは [ospf.clab.yml](ospf/ospf.clab.yml)。全リンクをOSPFエリア `0.0.0.0` のポイントツーポイントとして構成する。各リンクのコストは両端で同じ値に設定している。

```text
R1 -------- 10 -------- R2 (lo: 10.255.2.2/32)
  \                     /
   3                   2
    \                 /
             R3
```

| リンク | IPv4サブネット | 一方のインターフェース | 対向インターフェース | OSPFコスト |
| --- | --- | --- | --- | ---: |
| R1–R2 | `10.0.12.0/30` | R1 `eth1` · `10.0.12.1` | R2 `eth1` · `10.0.12.2` | 10 |
| R1–R3 | `10.0.13.0/30` | R1 `eth2` · `10.0.13.1` | R3 `eth1` · `10.0.13.2` | 3 |
| R2–R3 | `10.0.23.0/30` | R2 `eth2` · `10.0.23.2` | R3 `eth2` · `10.0.23.1` | 2 |

| ルータ | Router ID | FRR起動設定 |
| --- | --- | --- |
| R1 | `1.1.1.1` | [r1.conf](ospf/r1.conf) |
| R2 | `2.2.2.2` | [r2.conf](ospf/r2.conf) |
| R3 | `3.3.3.3` | [r3.conf](ospf/r3.conf) |

R2は `lo` の `10.255.2.2/32` をエリア0に広告する。Containerlabは `startup-config` で各ルータの設定を読み込み、FRRのOSPFデーモン `ospfd` を有効にする。

## 再現手順

Linux環境でGit、Docker、Containerlabを使用する。既存の起動記録ではContainerlab `0.83.0` を使用した。FRRイメージはトポロジーで `quay.io/frrouting/frr:containerlab-10.7.1` に指定している。以下は `sudo` を使う環境での例。

### 1. ラボを起動する

```sh
git clone https://github.com/piku-2/routing-protocol-lab.git
cd routing-protocol-lab/ospf
sudo containerlab deploy -t ospf.clab.yml
```

既存のラボで起動設定を反映し直す場合は `sudo containerlab deploy -t ospf.clab.yml --reconfigure` を実行する。この操作は対象ラボと生成済みの構成を削除して再作成するため、必要な設定やログは事前にラボの外へ保存する。既存ラボに対する通常の `deploy` が `no changes` と表示し、その直後に `% OSPF is not enabled in vrf default` が出た事例がある。

### 2. R1の隣接状態と経路を確認する

```sh
sudo docker exec clab-ospf-test-r1 vtysh -c 'show ip ospf neighbor'
```

R2（`2.2.2.2`）とR3（`3.3.3.3`）がともに `Full/-` になるまで、起動直後はこのコマンドを再実行する。その後、以下の出力を確認する。

```sh
sudo docker exec clab-ospf-test-r1 vtysh -c 'show ip ospf database router'
sudo docker exec clab-ospf-test-r1 vtysh -c 'show ip ospf route'
sudo docker exec clab-ospf-test-r1 vtysh -c 'show ip route 10.255.2.2/32'
```

OSPF経路表で `10.255.2.2/32` のコストが `5`、次ホップが `10.0.13.2`、出力インターフェースが `eth2` であることを確認する。FRRのIP経路表でも同じ次ホップと `Status: Installed` を確認する。

### 3. ラボを終了する

```sh
sudo containerlab destroy -t ospf.clab.yml
```

## 観測結果

リポジトリに保存した収束後のR1の実測ログを示す。

| 観測対象 | 実測結果 | ログ |
| --- | --- | --- |
| OSPF隣接状態 | R2・R3ともに `Full/-`。R2は `10.0.12.2`（`eth1`）、R3は `10.0.13.2`（`eth2`） | [ospf-neighbors.txt](ospf/results/ospf-neighbors.txt) |
| LSDB | エリア0に3台分のRouter-LSAがあり、リンクコストは設定値の10・3・2と一致。R2のRouter-LSAに `10.255.2.2/32` がメトリック0のスタブネットワークとして記載されている | [ospf-lsdb.txt](ospf/results/ospf-lsdb.txt) |
| OSPF経路表 | `10.255.2.2/32` のコストは5、次ホップは `10.0.13.2`、出力は `eth2` | [ospf-routes.txt](ospf/results/ospf-routes.txt) |
| FRRのIP経路表 | 同じ経路がOSPF由来、管理距離110、メトリック5で `Selected`・`Installed` | [ospf-selected-route.txt](ospf/results/ospf-selected-route.txt) |

R2のループバックを示すスタブのメトリックは0なので、R1からR2への直結経路は `10 + 0 = 10`、R3経由は `3 + 2 + 0 = 5` となる。OSPFの最短経路計算はリンクコストを足し合わせるため、R1の経路表にR3が次ホップとして入ったことは、設定とLSDBから求めた経路に一致する。

起動直後に取得した別の実測では、R1から見てR2は `Init/-`、R3は `Full/-` で、宛先の照会は `% Network not in table` だった。その後の再照会では両隣接が `Full/-` になり、コスト5の経路が登録されていた。

## リンク障害時の予測

R1–R3間のリンクが停止し、R1–R2間とR2のループバックが利用できる場合、再収束後のR1では、直結のR2を次ホップ（`10.0.12.2`、`eth1`）とするコスト10の経路が選ばれると予測できる。リンクを停止させた前後のログと切替時間は未採取。

## 参考文献

- [RFC 2328 — OSPF Version 2](https://www.rfc-editor.org/rfc/rfc2328.html) — §10 隣接状態、§12.4.1 Router-LSA、§16.1 最短経路計算
- [FRRouting 10.7 — OSPFv2](https://docs.frrouting.org/en/stable-10.7/ospfd.html) — インターフェース設定と観測コマンド
- [Containerlab — FRRouting](https://containerlab.dev/manual/kinds/frr/) — FRRノードの起動設定とデーモン
- [Containerlab — deploy](https://containerlab.dev/cmd/deploy/) — ラボの起動と再作成
