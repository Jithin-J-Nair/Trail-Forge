# TrailForge

TrailForgeは「エリア + テーマ + 所要時間」から、OpenStreetMap上の実在スポットだけを使った散策ルートを作ります。夕景の3Dプレビューと、OSMタグに根拠づけられた日英の説明文を生成し、検証後にGeoJSON/CSVへ書き出せます。

English overview: [README.md](README.md)

画面のスクリーンショットはリポジトリに含めていません。公開デモURLもありません。ローカルでは http://localhost:5173 を開きます。

## セットアップ

Node.js 22 以上が必要です。

```bash
npm ci
cp apps/api/.env.example apps/api/.env
npm run dev
```

http://localhost:5173 を開きます（`/api` は Vite 経由で API にプロキシされます）。

`LLM_PROVIDER` の既定は `mock` です。初回起動に Anthropic のキーは不要です。UI の言語は `?lang=ja` または `?lang=en` で切り替えます。

## アーキテクチャ

詳細は [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)。LLMキーはブラウザに出しません。ルート順はLLMではなくコードで決定します。根拠のない説明は `needs_review` のまま残り、モデルが作った架空の場所は除かれます。検証済みか人が承認した場所だけを GeoJSON/CSV に書き出します。

テーマは `culture` / `food` / `nature` / `shopping` / `nightlife` です。建物は OSM のフットプリント押し出しが既定で、最大 2,000 棟です。`GOOGLE_MAPS_API_KEY` を API に設定した場合のみ、プロキシ経由で Google Photorealistic 3D Tiles を読み込みます。タイルが載るまでは押し出しのままです。

## 開発コマンド

```bash
npm run typecheck
npm run lint
npm test
npm run build
```

貢献の手順は [CONTRIBUTING.md](CONTRIBUTING.md)、脆弱性の報告は [SECURITY.md](SECURITY.md) です。

## ライセンス

地図データ © OpenStreetMap contributors（ODbL）。アプリ本体は MIT。`NOTICE` を参照。

Built by [Jithin J Nair](https://github.com/Jithin-J-Nair).

## 制限

一部クラウドIPでは Nominatim が 403 になることがあります。その場合の地名検索は Photon にフォールバックします。Overpass が失敗したときは、サンプル都市を黙って表示しません。デモは `?demo=1` または `VITE_DEMO_MODE=true` のときだけ **DEMO DATA** と表示します。本番品質の文章には Claude/Ollama の設定が必要です。
