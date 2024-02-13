# 物理学科aiサーバのアクセス手順

## クイックアンサー

以下，コードは全てターミナルで実行．

1. `ssh-keygen` を実行して鍵を生成(`~/.ssh/id_rsa`が既存なら省略)(質問は基本無視してEnter連打でよい)
2. [ECCSポータル](https://portal.ecc.u-tokyo.ac.jp/)にログイン(User Nameは10桁共通ID，PasswordはUTASと同じ)し，[Upload your SSH public key](https://portal.ecc.u-tokyo.ac.jp/key_upload)から`~/.ssh/id_rsa.pub`(`~/.ssh/id_rsa`と**絶対に**混同しないこと！)をアップロード
3. `~/.ssh/config`に(無ければ`touch ~/.ssh/config`を実行して作成)以下を追記

    ```ssh-config
    Host eccs
    HostName ssh01.ecc.u-tokyo.ac.jp
    User <10桁共通ID>
    IdentityFile /Users/<ユーザ名>/.ssh/id_rsa
    ```

4. `ssh eccs`を実行してECCSに接続できることを確認(`ssh01:~ <10桁共通ID>$`のようなプロンプトが出れば成功，`exit`で切断)
5. `~/.ssh/id_rsa.pub`(`~/.ssh/id_rsa`と**絶対に**混同しないこと！)と10桁共通IDを付属のスレッドに投稿(全体共有が嫌な人は個人宛でも構いません)
6. `~/.ssh/config`に以下を追記

    ```ssh-config
    Host ai
    HostName ai.phys.s.u-tokyo.ac.jp
    User u<10桁共通ID>
    IdentityFile /Users/<ユーザ名>/.ssh/id_rsa
    ProxyJump eccs
    ```

7. 教授がaiサーバにアカウントを作ってくれるまで待つ
8. `ssh ai`を実行してaiに接続できることを確認(`[u<10桁共通ID>@ai ~]$`のようなプロンプトが出れば成功，`exit`で切断)

## SSHについて

SSH (Secure SHell)は

```mermaid
graph LR
    PC-.->|tunnel|ECCS;
    PC-->|proxy|ECCS;
    ECCS-->|normal ssh|ai;
```
