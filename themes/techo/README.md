# techo 手帳

方格紙底、螢光筆與重點框的 Hugo 主題，給常寫短文的繁體中文部落格。需要 Hugo 0.151 以上（標準版即可）。

## 放進既有網站

1. 把這個資料夾放到 `themes/techo`。
2. `hugo.toml` 設 `theme = "techo"`，並複製範例網站的 `[markup]` 與 `[related]` 設定。首頁註腳、目次層級與延伸閱讀靠它們才完整。不要開啟 Hugo 的 `mark` 擴充，螢光筆由主題處理，主題無法代為設定。
3. 建立 `content/random.md`，front matter 寫 `layout = "random"`，選單的「隨機」才有頁面。

## 寫作語法

| 想要的效果 | 寫法 |
|---|---|
| 螢光筆 | `==這句很重要==` |
| 重點框 | `> [!POINT] 標題`，下一行起每行用 `>` 開頭 |
| 注意框 | `> [!WARN]`，下一行用 `>` 開頭 |
| 引用框 | `> 一般引用` |
| Q&A | `{{< qa >}}` 與 `{{< /qa >}}` 之間寫「問題」，下一行寫 `: 回答` |
| 長文在首頁只顯示前段 | 在想截斷的地方放 `<!--more-->` |

GitHub 的 `[!NOTE]`、`[!TIP]`、`[!IMPORTANT]` 會變成重點框，`[!WARNING]`、`[!CAUTION]` 會變成注意框。

## 目次

貼文有三個以上的 `##` 標題時，自動出現目次，並把標題編成 1）與 ①，所以標題不用自己編號。
單篇可在 front matter 用 `toc = true` 或 `toc = false` 指定，門檻由 `params.tocMinHeadings` 調整。

## 設定（`[params]`）

`description` 網站介紹、`label` 頁首顯示的站名、`github` 頁尾連結、`[params.intro]` 側欄自我介紹（`title`、`text`）、`author` 頁尾名字、`email` 寫信給我（不填就不顯示）、`postsPerPage` 每頁篇數、
`tocMinHeadings` 目次門檻、`googleFonts` 設為 `false` 就改用電腦內建字型。

側欄的「近況」取自 `content/now.md` 的 `description`。

## 改顏色

在網站建立 `assets/css/custom.css`，覆寫變數，例如把螢光筆改成黃色：

```css
:root { --marker: light-dark(#fff06b, #6b5f14); }
```
