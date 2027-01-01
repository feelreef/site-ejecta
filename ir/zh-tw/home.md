---
sitetile-page: home
lang: zh-TW
image: /share.png
description: feelreef 網站的離開手冊：什麼跟著你走、什麼留下來，以及在你自己的電腦上重建整個網站的那一行指令。
title: REEF with Ejecta，來自 feelreef — 帶著整個網站離開的方法
---

## 你的網站是你的。這裡告訴你怎麼帶走。
%% sitetile: hero layout=split eyebrow="離開手冊" marquee="home.md|_site.md|_theme.md|theme.css|assets/|_redirects" %%
![三個檔案飄在空中：一頁 markdown、一份主題樣式表和一個 assets 資料夾](/eject.svg)

這是 feelreef 網站的離開手冊：什麼跟著你走、放在哪裡、什麼留下來，以及在你自己的電腦上重建網站的真實指令。你正在讀的這一頁，是由任何人都能下載的算繪器，從它自己的 markdown 建出來的。這個網站的 repo 也是公開的，你可以把它 clone 下來，自己建出這一頁。

[閱讀手冊](/leaving-reef) [看它重建](/demo)

## 「eject」實際交給你的東西
%% sitetile: prose %%
一個 feelreef 網站就是一個裝著純文字檔的資料夾。不是資料庫裡的一列，不是專屬格式的一包東西，也不是為了匯出臨時發明的格式。這些檔案**就是**網站本身，算繪器讀的正是它們：

```
your-site/
├─ ir/
│  ├─ home.md          →  /
│  ├─ leaving-reef.md  →  /leaving-reef
│  ├─ _site.md         導覽、頁尾、品牌、字型
│  └─ _theme.md        配色、字體、形狀，以 token 表示
├─ theme.css          你的外觀，由 _theme.md 編譯而成
└─ assets/            圖片，以及 _redirects
```

一頁就是 markdown，每個區塊再加一行 `%% sitetile: grid cols=3 %%` 指定版面。`home.md` 變成 `/`，`about.md` 變成 `/about`。用任何文字編輯器打開，讀起來就是文字。整個內容模型就這麼多。[Every coral](/corals) 把十四種版面各算繪一次，並附上產生它們的 markdown（英文）。

## 跟著你走
%% sitetile: grid cols=3 eyebrow="你的" surface=tide %%
### 每一頁，原封不動
用 `get_pages` 讀回來，一次最多一百個檔案。拿到的就是 markdown 本身，途中沒有任何重新詮釋的轉換步驟。
### 你的外觀
`ir/_theme.md` 以 token 記下配色、字體和形狀；`theme.css` 是這些 token 編譯成的一段 CSS 自訂屬性，放在你的 repo 裡。算繪器本身不附任何具名主題，公開原始碼裡的 `src/themes/` 是刻意留空的。
### 你的圖片和轉址
上傳的媒體放在 `assets/`，從網站根目錄提供。頁面退役時，轉址規則會加到 `assets/_redirects`。這是一個純文字檔，跟著資料夾一起走，其他靜態主機也能直接讀。

## 留下來
%% sitetile: grid cols=3 eyebrow="我們的" surface=shore %%
### 主機代管
預覽建置、發佈、底下的 Cloudflare Pages 專案，這些是我們的。離開代表你要自己建置網站（一行指令，見下方），再把輸出放到你選的主機上。
### git remote，通常是
每個網站的 repo 都放在 feelreef 的 GitHub 組織裡，預設不公開。把網站轉交給別人並不會搬動 remote，目前也沒有自助 clone。**這個網站是刻意的例外**：它的 repo 公開，下面的做法才有真的東西可以 clone。你的不會公開，除非你提出要求。
### 任何背後有伺服器的東西
付費牆停止之後，會員限定文章就是一個普通的 markdown 檔。訂單、付款和表單送出的內容，屬於當初處理它們的服務。你的文字可以離開，圍繞著它運轉的機器不會。

## 在別的地方執行
%% sitetile: prose %%
算繪器是公開的，採 MIT 授權：[github.com/CVERInc/tile](https://github.com/CVERInc/tile)，套件是 `packages/sitetile`。這個網站也是：[github.com/feelreef/site-ejecta](https://github.com/feelreef/site-ejecta)。兩者合起來，就是一套你能在自己電腦上從頭跑到尾的建置流程，不需要任何帳號：

```sh
git clone https://github.com/feelreef/site-ejecta
git clone https://github.com/CVERInc/tile
SITE=$PWD/site-ejecta

cd tile/packages/sitetile/astro
rm -rf content/* blog/*     # its own demo pages

# your pages, plus _site.md and _theme.md
cp -R "$SITE"/ir/.    content/
cp "$SITE"/theme.css   src/themes/ejecta.css
# everything served from the site root
cp -R "$SITE"/assets/. public/

npm install                 # Node 22.12 or newer
SITE_URL=https://ejecta.feelreef.com npm run build
```

`dist/` 就是這個網站：靜態的 HTML 和 CSS，可以放到任何主機上。把那三行複製指令改指向你自己的 `ir/`、`theme.css` 和 `assets/`，建出來的就是你的網站。[手冊](/leaving-reef)（英文）一步一步帶你走，從怎麼把自己的檔案拿出來開始。

## 搬進來是另一個方向
%% sitetile: prose %%
如果你要找的是搬*進來*的方法，也就是把現有的 Wix、WordPress 或 Squarespace 網站帶到 feelreef，那項服務在 [feelreef.com/atoll/ejecta](https://feelreef.com/atoll/ejecta)，不在這裡。

## 閱讀手冊
%% sitetile: cta button="如何離開"→/leaving-reef %%
一步一步來，附上真實的檔名和工具名稱。[示範頁](/demo)就在這個網站上驗證這個說法，[every coral](/corals) 則展示這個格式能畫出什麼。這三頁目前只有英文。
