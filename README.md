# renovate-config

kangaechu のリポジトリで共通利用する Renovate の設定プリセット。

## 使い方

各リポジトリの `renovate.json` に次を置く。

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>kangaechu/renovate-config"]
}
```

## 方針 (default.json)

- `config:recommended` をベースに、タイムゾーンは Asia/Tokyo、スケジュールは 19 時以降。
- Dependabot で使っていた cooldown 相当として、major は公開から 14 日、minor は 7 日、patch は 3 日待ってから PR を出す。
- minor / patch は manager (Go modules、Docker、GitHub Actions、gems、npm、crates、Python、Terraform) ごとに 1 つの PR にまとめる。major は個別。
- `go.mod` の `go` ディレクティブは最新の Go に追従させる (`rangeStrategy: bump`)。Dependabot では更新されなかった項目。
- `.ruby-version`、`mise.toml`、Dockerfile の `ARG` 経由の `FROM`、ワークフロー内の `node-version` などの言語バージョン、`.terraform-version` / `required_version` も Renovate の標準 manager で追従する。
- `.github/workflows/actions.lock` がある場合、アクション更新時に Renovate が `gh actions-lock` で再生成する。

## 変更の確認

```sh
npx --yes -p renovate renovate-config-validator default.json
```
