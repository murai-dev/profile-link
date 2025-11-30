# Profile Link - SNS用リンクまとめページ

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Lighthouse Score](https://img.shields.io/badge/Lighthouse-100%2F100-brightgreen.svg)](https://developers.google.com/web/tools/lighthouse)

SNSのプロフィールに貼る「リンクまとめページ」を簡単に作成できるソースコード。
Linktreeのような機能を、**独自ドメイン**で運用したい方に最適です。

## 特徴

- **Lighthouse 100点** - 高いパフォーマンス
- **レスポンシブ対応** - PC・スマホどちらでも美しく表示
- **簡単カスタマイズ** - HTMLを触らずdata.jsを編集するだけ
- **外部依存なし** - 外部スクリプト不使用で高速・安全
- **完全無料** - オープンソース（MITライセンス）
- **ダークモード対応** - ユーザーの設定に自動対応
- **アクセシビリティ** - スクリーンリーダー対応

## プロジェクト構成

```
profile-link/
├── public/
│   ├── index.html          # メインHTML
│   ├── css/
│   │   └── style.css       # スタイルシート
│   ├── js/
│   │   ├── script.js       # メインスクリプト
│   │   ├── data.js         # あなたの設定ファイル（gitignore）
│   │   └── data.js.sample  # サンプル設定ファイル
│   └── images/
│       ├── favicon.ico     # ファビコン
│       ├── icon-192.png    # PWA用アイコン
│       ├── icon-512.png    # PWA用アイコン
│       └── og-image.png    # OGP画像
├── README.md
├── LICENSE
├── .gitignore
└── manifest.json           # PWA設定
```

## クイックスタート

### 1. プロジェクトをダウンロード

```bash
git clone https://github.com/ymurai/profile-link.git
cd profile-link
```

### 2. 設定ファイルを作成

```bash
cp public/js/data.js.sample public/js/data.js
```

### 3. `data.js` を編集

```javascript
const profileData = {
  profile: {
    name: "あなたの名前",
    bio: "プロフィール説明文",
    avatarUrl: "./images/avatar.svg",
    backgroundColor: "#f5f5f5",
    textColor: "#333333",
    accentColor: "#4a90e2"
  },
  links: [
    {
      title: "公式サイト",
      url: "https://example.com",
      icon: "🌐"
    }
    // 他のリンクを追加...
  ],
  social: [
    {
      platform: "twitter",
      url: "https://twitter.com/ymurai",
      label: "Twitter"
    }
    // 他のSNSを追加...
  ]
};
```

### 4. ブラウザで確認

`public/index.html` をブラウザで開く

## デプロイ方法

### GitHub Pages の場合

1. GitHubリポジトリを作成
2. `public/` ディレクトリの内容をプッシュ
3. Settings>Pagesで公開

### Netlify / Vercel の場合

1. リポジトリを連携
2. `public/` ディレクトリを公開ディレクトリに設定

### レンタルサーバー の場合

`public/` ディレクトリの内容をFTPでアップロードする

## カスタマイズ

### カラー変更

`data.js` の `profile` セクションで色を変更:

```javascript
profile: {
  backgroundColor: "#1a1a1a",  // 背景色
  textColor: "#ffffff",        // テキスト色
  accentColor: "#ff6b6b"       // アクセントカラー
}
```

### リンクボタンの追加

`links` 配列に新しいオブジェクトを追加:

```javascript
links: [
  {
    title: "新しいリンク",
    url: "https://example.com",
    icon: "🎉"  // 絵文字アイコン（省略可）
  }
]
```

### SNSアイコンの追加

対応プラットフォーム: Twitter, Instagram, YouTube, GitHub, Facebook, LinkedIn, TikTok, LINE, Discord

```javascript
social: [
  {
    platform: "instagram",  // プラットフォーム名
    url: "https://instagram.com/username",
    label: "Instagram"
  }
]
```

## スクリーンショット

（※ここにスクリーンショットを追加してください）

## 技術スタック

- Pure HTML5
- Pure CSS3 (CSS Variables, Flexbox, Grid)
- Vanilla JavaScript (ES6+)
- **外部ライブラリなし**

## Lighthouse スコア

- Performance: 100
- Accessibility: 100
- Best Practices: 100
- SEO: 100

## ライセンス

MIT License - 自由に使用・改変・配布できます

## 関連リンク

- [デモサイト](https://ymurai.github.io/profile-link/)

## 📮 お問い合わせ

- GitHub Issues: [こちら](https://github.com/ymurai/profile-link/issues)
