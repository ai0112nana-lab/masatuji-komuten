# 正辻工務店 ホームページ（制作中）

地域の工務店「正辻工務店」の公式サイトのソースコードです。現在は骨組み（スケルトン）段階です。

## 公開先
- 仮公開: Cloudflare Pages（`*.pages.dev` の無料URL）
- コード管理: このGitHubリポジトリ
- 独自ドメイン: 後日付け替え予定

## 構成
- `index.html` トップ
- `services.html` 事業内容
- `works.html` 施工事例
- `company.html` 会社案内
- `contact.html` お問い合わせ
- `404.html` ページが見つからない場合
- `style.css` 共通デザイン

## 実装メモ（ポートフォリオ）
- 静的HTML/CSSのみ（ビルドなし）で、表示が速く保守が軽い構成
- セマンティックHTML、レスポンシブ対応、アクセシビリティ配慮（navのaria-label等）
- GitHub → Cloudflare Pages の自動デプロイを予定
