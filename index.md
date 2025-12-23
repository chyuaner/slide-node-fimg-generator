---
marp: true
title: Yuan 的 HTTP Echo Server
image: ./img/cover.png
theme: default
paginate: true
footer: 
style: |
    section.lead h1, section.lead h2 {
        text-align: center;
    }
    /*img {
        height: 14rem;
    }*/
    img[alt~="center"] {
        display: block;
        margin: 0 auto;
    }
    .columns {
        display: grid;
        grid-template-columns: repeat(2, minmax(0, 1fr));
        gap: 1rem;
    }

---
<!-- _paginate: skip -->
![bg right:50%](./img/screenshot-long(c).png)

# Yuan 的 Fimg佔位圖產生站
## 專案介紹 與 開發心得

* Demo: <https://fimg.yuaner.tw>
* 專案原始碼 <https://github.com/chyuaner/node-fimg-generator>
* 本投影片的原始碼 <https://github.com/chyuaner/slide-node-fimg-generator>



*Yuan Chiu <chyuaner@gmail.com>*

-------------------------------------------------

# 簡介
以在CDN原生直接運行的條件下，重新復刻 Fake images please? 的原有功能。在設計網站時，在已知尺寸的情況下，可快速插入預留圖可以幫助您排版。

並在原有的網址結構基礎下，加入分組式的網址結構，預留未來加入其他內容類型的彈性。

同時也新增邊緣背景設計的功能，方便用於製作螢幕截圖示意圖、簡報圖美化用途。

---

# 專案簡介

復刻 Fake Image Please!
完全可由URL直接控制要

* 提供傳統佔位圖的基本功能
* 邊緣背景設計
* 提供 .svg .png .ico 格式

---

# 專案特色

---

# 復刻 Fake Image Please!
![bg right](./img/fakeimgplease.png)
復刻 Fake Image Please! 原有所有功能，包含


* /300/
* /250x100/
* /350x200/ff0000,128/000,255
* /200x100/?retina=1&text=こんにちは&font=noto
* /350x200/?text=World&font=lobster


---

# 預留佔位圖
![bg right 70%](https://fimg.yuaner.tw/300)
基本上是復刻Fake images please?主要的功能

* 一般預留圖 <範例>
* 自訂文案預留圖
* 自訂背景色與文字顏色的預留圖
* 支援繁體中文、日文、韓文 
* 支援Emoji字元
* scale 直接放大 （但也支援retina=1用法）
* 支援Discord的貼圖語法

---

# 邊緣背景設計
![bg right 90%](https://fimg.yuaner.tw/300x150/bg/10/5/10/tpl(drool-l)/ph?text=邊緣背景示範)
受到Gnome應用程式Gradia啟發，大幅借鑒的邊緣背景設計
* 帶有帶有陰影的透明邊緣的預留圖
* 帶有帶有圓角陰影的圖案邊緣的預留圖

---

# 背景圖片
![bg right](./img/tpls.png)
使用此字段，可決定要使用的背景圖片
```
tpl(drool-l)
```

目前有提供的背景如右圖 →

---

# 浮水印

![](https://fimg.yuaner.tw/bg/15/0/10/tpl(adwaita-l)/ph/500x150/2D4556/FFF?text=測試&scale=2&debug=1)
目前僅開放 `debug=1` 方便測試用

---

# 精心設計的網址結構

---

# 網址結構
網址結構精心設計，盡可能簡化以外同時預留功能擴充性

![](/img/eurl.png)

基本上分為四大部份：

* [畫布大小]： 直接定義整張圖片最大的大小，以px為單位。選填：若不填寫將會以主內容來決定這張圖的大小。
* [邊緣背景]： 基本上是/bg/...開頭，可設定邊緣間距與背景顏色陰影。選填：若不填寫將會以主內容佔據整張圖。
* [主內容]： 設定主要內容的顏色、文字內容。目前僅提供ph(PlaceHolder)類型。
* [額外設定]： 可設定 filetype=[svg|png]、scale=2、debug=1

---

# 網址參數

在 大小相關、背景相關 都模組化，盡可能讓概念重複使用

<div class="columns">
<div id="left">

#### 大小相關
適用於：`canvas-size`、`padding`、`shadow`、`radius` 的部份
- `[int]`：會當作整個畫布的%比例來處理
- `[int]p`：會直接以px為單位
- `[int]x[int]`：
- `[int]px[int]p`：


</div>
<div id="right">

#### Color 顏色
- Hex 代碼（例：`ff0000`）
- Hex+Alpha（例：`ff0000,128` 代表 50% 透明度）。
- 背景圖片id （例：`tpl(drool-l)`）

</div>

---

### 多檔案格式輸出

本專案提供輸出SVG與PNG格式，並提供三種方式控制你想拿的檔案格式：

若網址參數帶入 `?filetype=png` ，或是 Header帶入 `Accept: image/png`，或是網址結尾以 .png 字串的話，就控制由png輸出。 

優先順序： 
`?filetype=png` > `.png` > `Accept: image/png`

---

## 預設格式的理由
雖然Fake images please?原本是以png為主，不過在本次專案中，將改以SVG為預設。

### SVG
主流瀏覽器都支援，而且可直接拿來以`<img src="img.svg">`的方式直接使用，而且對於後端來說也只需要整理好輸出文字結構即可，不須處理畫面渲染，對後端來說幾乎0負擔，對使用者來說該圖片可自由放大都不會模糊失真。

### PNG
主流的圖片格式，絕大部分軟體都支援，可用於PPT簡報，或是其他用途使用。

---

## 控制參數的優先順序
主要考量是以操作直覺性為主！

##### 1. ?filetype=png （由URL Query參數決定）
考量這個為最優先，是考量到使用者可能會用Postman Params界面，會希望能在界面上方便用句選取消的方式來控制

##### 2. .png （由副檔名決定）
對人類使用者與一般客戶端程式來說，最直覺也最習慣的指定方式

##### 3. Accept: image/png （由HTTP Header決定）
主流瀏覽器與比較成熟的客戶端，在發送HTTP Request時，就會直接順便宣告要接受什麼格式

##### 4. 都沒指定
目前直接以SVG為主。下述以SVG為主的理由：

---

# 全功能的前端UI

![](https://fimg.yuaner.tw/bg/10/5/3/ph/1920x1080/dadada/81695B)

雖然可完全由URL控制，但...你可能還是想要有所見即所得的東西～

---

## RWD支援

| Phone | Tablet | Desktop |
| -------- | -------- | -------- |
| ![](https://fimg.yuaner.tw/360x760)     | ![](https://fimg.yuaner.tw/1024x768)     | ![](https://fimg.yuaner.tw/1920x1080)     |

---

## 支援 Dark Mode設計


| Column 1 | Column 2 |
| -------- | -------- |
| ![](https://fimg.yuaner.tw/1920x1080)     | ![](https://fimg.yuaner.tw/1920x1080)     |

---

## 對齊網址結構

![](https://fimg.yuaner.tw/604x1101)

用顏色區分四大部份，並與網址欄對齊

至於選用部份，若不使用，會整塊隱藏來釋放空間

---

## 特製的下拉式選單

因應有選擇圖片、字體需求，特別重新設計下拉式選單

| 背景選擇 | 字體選擇 |
| -------- | -------- |
| ![](https://fimg.yuaner.tw/536x268)     | ![](https://fimg.yuaner.tw/536x268)     |

---

## 特製的下拉式選單

* 額外製作 `<select>` 
* 以daisyUi提供的 Menu Component為主，不再重複造輪子
* 為了保有NoJS相容性，當使用者關閉JS執行環境時，原生的`<select>`將會顯示

---

## 顏色選擇器
![](https://fimg.yuaner.tw/552x59)

---

## 提供嵌入碼
![](https://fimg.yuaner.tw/804x145)

---

## UI/UX談: 首頁設計

為本站第一門面，有兩大需求
* 需要讓使用者一眼就知道可以完全URL控制操作
* 

重要的一定會放在

---

## UI/UX談: 使用說明排序

需求


---

# 前端方面的技術

* Astro以靜態頁為主，高效能為主（所有）
* 大量使用grid與flex排版，兼顧手機版、平板UI
* 導入Pjax，兼顧傳統換頁式相容性，同時導入流暢的現代網頁瀏覽體驗

---

# 背景圖、字體資源

---

## 字體
基本上以繁體中文為主，但是會

---

## lobster 字體搭配中文字的處理
本專案復刻fakeimg please!，fakeimg please!官方範例有提到 `font=lobster` ，但這個字體遇到中文字會變方塊字

所以找了免費授權裡最接近的就是
就設定成

---

## 背景圖

基本上是復刻 Gnome應用程式 Gradia，

---

# 來談談開發心得與經驗...

---

## 專案緣起

* fakeimg please!原網站已經失效
* 主機資源吃緊
    * 雖然我有拉fakeimg please!原始碼在自己VPS上架（免費主機不穩）
    * 希望由Cloudflare直接服務（要遷就主機執行環境限制）
        * Python (fakeimg please!是Python寫的)
* 需要和原本舊有的完全相容

想說需求不複雜，想說乾脆自己重做一個專案！

---

## 支援多種伺服器環境

基本上與 echo-server 專案一樣，本後端是以Serverless Edge無伺服器為前提重新開發的

* Serverless Edge 原生直接運行
    * 支援Cloudflare Workers原生
    * 支援Vercel Edge模式原生
* 傳統獨立後端應用程式，可當傳統VPS環境建置

Serverless架構的好處，可以參考 echo-server 開發心得投影片

---

## 上架談
其實本專案一開始是以Cloudflare Workers完全直接服務為前提開發的，但...

Cloudflare只能處理低負載運算（ <10ms ）

* 圖檔大小受限
    * 實測 1920x1080 是極限，4K不可能
* 陰影相關負荷太大，一旦用上，直接爆掉！
    * box-shadow
    * filter: drop-shadow
* 圓角處理負荷也大
    * border-radius

---

## shadow相關的對策
製作已渲染的陰影圖檔，然後用拼接的方式

但...
* 邊緣大小參數就無法彈性
* 無法處理圓角

---

## 加入 tpl(drool-l) 背景圖

* Edge環境沒有 fs 概念，無法直接讀檔，需要由ArrayBuffer直接處理
* 一旦用上圖片檔（就是背景圖），也直接影響I/O，因為是給ArrayBuffer處理，直接導致CPU、RAM佔用衝高

---

# 另尋雲端運算空間
依然不用VPS傳統完整主機的考量
* 流量用量不高，長時間開著卻沒人用，很浪費資源
    * 流量不高的情況下，按用量計費比較省成本
* 本專案需求單純，沒有複合式功能需求

最後另尋到的就是Vercel這家

---

# Vercel
* 其實 @cf-wasm/og 核心套件的根本，就是來自於 vercel/og ，理論上圖檔渲染處理應該要能全功能運作
* 支援：Edge模式、Serverless(NodeJS)模式
    * 本專案開發前提就是Cloudflare Workers(Edge)可以當後端用
* 也支援git push上傳後，自動部署

---

# 支援Vercel的設計考量

因為此專案已經設計以Cloudflare Workers為主，所以需要在不破壞、不更換框架的情況下加入Vercel的支援

但...

---

# Vercel專用進入點

雖然Vercel有提供三種進入點：
- src/app/

但是實測，只有Next.JS可以運作

---

# 完全靠Vercel？
既然Vercel能運作，那可以完全取代掉Cloudflare Workers嗎？

問題是 Vercel免費帳號的額度：
CPU運算總時間，一個月內只有4hr

![](https://fimg.yuaner.tw/400x200?text=Vercel額度表)

一旦爆掉，就是要重等一個月...這一個月都要停服？

---

## 最後目前部署方案
本站是採用雙層混合伺服器的方式來建置

公網 -> Cloudflare CDN -> Cloudflare Workers -> Vercel

* Cloudflare CDN
    * 將已生成過的圖片在CDN層留快取
* Cloudflare Workers
    * 純svg處理、運算負擔不重的情況下
* Vercel
    * 需要產出png圖片渲染，運算負荷重的需求

分擔Cloudflare Workers與Vercel的資源

---

# Cloudflare Workers的處理方式

從「自訂網域」轉變成「自訂路由」
    Cloudflare Workers不再是最終後端，變成僅是中間站

![](https://fimg.yuaner.tw/708x708?text=CF%20Worker路由Dashboard)

程式碼在Cloudflare專用進入點那邊，依循以下原則：

SVG一律都在Cloudflare處理，以下規則僅套用在png情況
* 一旦有用到陰影，直接導流到下游主機商
* 有用到檔案，而且總大小超過1600x900，導流到下游主機商

---

# CDN快取
雖然大家都說，但實際上會不會用就是另一回事了...
對，我是在說我自己😅

---

# Cloudflare CDN

* Cache-Control: public, max-age=3600
* Last-Modified: Wed, 21 Jan 2020 07:28:00 GMT
* cf-cache-status: HIT

---

# Cloudflare CDN 控制對策

* 程式碼做Middleware層
* 設置有效快取一年：Cache-Control: public, max-age=31536000
    * 反正這種本來就是做成API開放介接的，本來就不應該一直改動
* 直接寫死 Last-Modified: Fri, 19 Dec 2025 06:50:03 GMT
    * 如果程式碼有會影響圖片生成的改動，就改掉這參數讓CDN強制重刷

---

# cf-cache-status: DYNAMIC

預設只針對明顯就是「靜態」檔案才有效

網址如果遇到後面有 `?key=value` 這類參數，就不會有快取

需要去Cloudflare Dashboard那邊調整

---

# Cloudflare CDN 實測

cf-cache-status: MISS
cf-cache-status: HIT

---

# 終極傳統部署方案

本專案已經設計傳統NodeJS後端程式模式可直接獨立運作，並部署在傳統VPS主機上。

若Cloudflare Workers與Vercel都已經無法負擔不足的話，可立即改以傳統方式上線。

---

## 未來可能會做的功能
本專案在網址結構設計上，已經預留不同類型與用途，所以有可能會增添PlaceHolder以外的用途

* 內建icons圖示資源
    * 猶豫要不要加入Font Awesome支援：有點擔心會導致
    * 將幾個常用圖示以SVG寫死，整理成陣列表
* Code程式碼圖片（復刻 carbon.now.sh 功能）
* 生成今日日期圖片（可整合到網站、部落格）
    * 需要配合CDN快取控制，不然會變成1年永遠都沒更新😛 
* 開放使用者上傳自己準備的圖片（拿來製作「邊緣背景」用途）
* 帶入對方網址，做網頁截圖
    * 但可能不會公開開放，擔心自己主機會被濫用拿來做攻擊別人的節點

---

# 大概就醬，歡迎來玩玩

https://fimg.yuaner.tw