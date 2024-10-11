# Under construction!
このページは開発途中の機能について取り扱っています。   
取り扱っているAPIやイベントなどはいつでも変更される可能性があるため、コンセプト程度に見てください。

# PepperMint+ 視聴ページを改変する第一歩
PepperMint+ の視聴ページは静的ページではないため、スクリプトからの改変には少し注意するべき点があります。   
このページでは、視聴ページの改変を行う例について掲載します。   
> [!NOTE]
> レイアウトを維持して見た目を変更したい場合は、単にUserStyleで十分なこともあります。   
> 視聴ページのクラス名は圧縮されていたりしないので、Stylus(拡張機能)などを使用して簡単にデフォルトのスタイルをオーバーライドできます。

## イベントを使う
PepperMint+は即時でページを改変しません。`document_start`の時点では、まだページはオリジナルのままになっています。   

> [!IMPORTANT]
> UserScriptの実行タイミングを`document_end`や`document_idle`にすることは推奨されません。   
> 実行タイミングを遅延させると、イベントを待ち受けるには遅すぎる可能性があります。   

PepperMint+が最低限の描画を完了するまで待つには、**イベントリスナー**を使います。   

```js
document.addEventListener("pmw_informationReady", (e) => {})
```
documentの`pmw_informationReady`イベントは、**動画情報,コメント情報,アクショントラックID**の全準備が整い、最低限のレンダーが行われた時に発火します。   
このイベントは、リンクなどから別の動画に移動した場合でも発火します。   
  
プレイヤーコントロールの追加やvideo要素に対するイベント追加などは、このイベントの発火時に行うことができます。   
この時点ではコンテンツツリーやレコメンドは未取得であるため、それに関連するコンポーネントは描画されていません。    

また、引数`e`のオブジェクトから取り出せる`detail`にはJSONがあり、   
`JSON.parse()`すると`videoInfo`から動画情報,`commentContent`からコメント情報,`actionTrackId`からアクショントラックIDをそれぞれ取得できます。   

## プラグインリストへの表示
ID `pmw-plugin-list`のプラグインリストは、視聴ページUIの外に置かれるプラグインリストです。   
ページの最下部に位置し、フッターとしての役目も担っています。

視聴ページを改変するスクリプトは、ここに表示を作成しておくことを推奨します。   
また、その表示を使用して、自身のスクリプトがすでに表示を改変済みかどうか確認しておくと良いでしょう。

以下のクラス名で、デフォルトのプラグイン表示スタイルを適用できます。(ここでの3要素はすべて`<div>`です)   
- 親要素 `plugin-list-item`
- - タイトルを表示する要素 `plugin-list-item-title`
- - 概要を表示する要素 `plugin-list-item-desc`

# 要素特定の方法
表示を改変する要素を特定する場合は、`getElementById()`と場合によっては`getElementsByClassName()`(または`querySelector()`系)を使用します。   
各コンポーネントの親には、固有のIDが割り振られています。   
その親に直接手を加えるだけで良い場合は、`getElementById()`を使用してください。   

さらに細かい要素を特定して改変する場合は、`getElementsByClassName()`や`querySelector()`,`querySelectorAll()`などを使用します。   

# 要素リスト
## 推奨される要素
以下のID/Classを持つ要素は、全体の再レンダリングを引き起こす可能性が少なく、最低限のコードで要素を追加して維持することができます。   
基本的にはここに要素を追加することを推奨します。   
この子要素が必ずしも安全であるとは限らないため、実際に追加した要素が基本的なシチュエーションで表示を維持できるかを確認してください。
- ID: `pmw-header` ヘッダー
- ID: `pmw-container` ヘッダーとフッターを除くコンテンツのコンテナ
- ID: `pmw-plugin-list` プラグインリスト
- ID: `pmw-videoinfo` 動画情報コンテナ(`pmw-container`の`watch-type`が`stacked`ではない場合に限る)
- ID: `pmw-player` プレイヤーコンテナ
- ID: `pmw-playercontroller` プレイヤーコントローラーコンテナ
- - Class: `playercontroller-container-left` プレイヤーコントローラー左
- - Class: `playercontroller-container-center` プレイヤーコントローラー中央
- - Class: `playercontroller-container-right` プレイヤーコントローラー右
- ID: `pmw-commentinput` コメント入力コンテナ
- ID: `pmw-videoactions` 動画アクションコンテナ
- ID: `pmw-mylists` マイリストコンテナ
- Class: `stacker-tabbutton-container` スタッカータブボタンコンテナ
## 常に維持されない要素
対して、以下にリストするID/Classを持つ要素とその子要素は、ユーザーのアクションによって随時アンマウントされることがあります。   
ここに表示を追加したり改変する必要がある場合には、MutationObserverなどの要素監視を必要とします。
- ID: `pmw-commentlist` コメントリスト (アンマウント)
- ID: `pmw-playlist` 再生リスト (アンマウント, デフォルトが非表示)
- ID: `pmw-videoinfo` 動画情報コンテナ (`stacked`の場合は別のタブに切り替えられた場合, アンマウント, デフォルトが非表示)
## 操作が発生する要素
以下にリストする要素は、内部のスクリプトによってデータが変更される可能性が非常に高く、要素を直接改変する場合には注意が必要です。
- ID: `pmw-element-video` (`src`の更新)
- ID: `pmw-element-commentcanvas` (キャンバスの更新)

# サンプル
プレイヤーコントローラーにクリックするとアラートを表示するボタンを追加するUserScriptのサンプル。
```js
// ==UserScript==
// @name         Hello-PepperMintWatch
// @namespace    cyaki_hello_peppermintwatch
// @version      2024-08-26
// @description  try to take over the world!
// @author       CYaki
// @match        https://www.nicovideo.jp/watch/*
// @icon         https://www.google.com/s2/favicons?sz=64&domain=nicovideo.jp
// @grant        none

// @run-at       document-start
// ==/UserScript==

(function() {
    'use strict';
    const elementId = "pmwp-cyaki-hellopmw"

    document.addEventListener("pmw_informationReady", (e) => {
        console.log(document.body.innerHTML)
        // すでにプラグインリストに表示がある場合は何もしない
        if ( document.getElementById(elementId) ) return;
        // プラグインリストにプラグインを表示する(推奨)
        const itemElem = document.createElement("div");
        itemElem.id = elementId;
        itemElem.className = "plugin-list-item"
        itemElem.innerHTML = `<div class="plugin-list-item-title">
             Hello PepperMintWatch
        </div>
        <div class="plugin-list-item-desc">
            UserScriptのプラグインサンプル
        </div>`
        const pluginListElement = document.getElementById("pmw-plugin-list")
        pluginListElement.appendChild(itemElem)

        // 要素を作成
        const customPlayerControlButton = document.createElement("button")
        customPlayerControlButton.type = "button"
        customPlayerControlButton.innerHTML = `HELLO`
        // ボタン処理の作成
        customPlayerControlButton.addEventListener("click", () => {
            alert("Hello!")
        })
        // プレイヤーコントローラーの左サイドをピックアップしてappendChild
        const playerControlLeftElement = document.getElementsByClassName("playercontroller-container-left")[0]
        playerControlLeftElement.appendChild(customPlayerControlButton)
    })
})();
```