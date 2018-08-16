Githubのwikiでページをカテゴリー分けする
===

このページではGithubのwikiにおいてページをカテゴリー分けする方法を記載する。

# 方法

`_Sidebar.md`に以下のように記載することでカテゴリー分けを実現することが可能。

（HTMLの`details`タグを使用するだけ）

```Markdown
[Home](Home)

<details>

<summary>運用</summary>

[運用ルール](./OP_rules)

</details>

<details>

<summary>技術調査</summary>

<details>

<summary>その他</summary>

[Githubのwikiで階層構造的に表示する](./TI_wiki)

</details>

</details>
```

**表示結果**

![表示結果](img/TI_wiki_image01.png)