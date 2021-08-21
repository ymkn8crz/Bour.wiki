# Branch
`feature/exercise_base`を課題の起点ブランチとします。ここからご自身の作業ブランチを切って作業してください。

ブランチ名は`feature/XXX_base`（XXXは任意、例: feature/john_base）でお願いします。
良いと思ったbaseブランチならびにコードは採用する場合があります。

模範解答は`feature/sample_base`ブランチです。カンニングするかどうかはお任せします。
作業ブランチ切ったらその後のコミット粒度などはお任せします。

# Page 
トップ画面	http://localhost:3000/

セリーグ画面	http://localhost:3000/central

パリーグ画面	http://localhost:3000/pacific

# Exercise
問題は説明がない限りそれぞれ独立して作成しているので、どの問題から始めてもらって構いません。

コード理解で時間がかかると思うので、**甘すぎるヒントを随時出していく予定なのでどんどん質問してください**。

## 1. 

パリーグ画面のタイトルが「ぱしふぃっくりーぐ」とひらがなになっているので、「Pacific League」に変更してください。

## 2. 

セリーグ画面、パリーグ画面のスライドアップダウンの開閉する時間が長すぎるので、ちょうどいい時間になるように修正してください。

hint  https://zenn.dev/ymkn8crz/articles/25c7962dd20d54

## 3. 

トップ画面のスライダーについて、6枚目⇔1枚目の移動ができるようにしてください。

hint  https://www.webdesignleaves.com/pr/plugins/swiper_js.html#h4_index_7

## 4. 

セリーグ画面、パリーグ画面の「名鑑について」の`message`を正しく読み込めるようにしてください。

## 5. 

セリーグ画面のコードを参考にして、パリーグ画面の名鑑のマークアップをコンポーネントに差し換えてください。（画像は7で修正する）

## 6. 

セリーグ画面の阪神タイガースのメモが長すぎるので、以下の仕様に変更してください。

メモが100文字を超えたとき

・100文字目までは表示し、101文字目以降は非表示にする代わりにインライン要素で`[続きを読む]`を表示

<img width="722" alt="スクリーンショット 2021-08-21 205848" src="https://user-images.githubusercontent.com/75177154/130321099-7762ae1f-f1d1-4531-86d5-55592fe972d1.png">

・`[続きを読む]`クリックするとメモが全て表示される

<img width="721" alt="スクリーンショット 2021-08-21 205908" src="https://user-images.githubusercontent.com/75177154/130321102-6f0a75f4-2577-4627-a554-41773a0e8a5a.png">


メモが100文字以内のとき

・すべての文字数を表示する

マークアップはこんな感じで
```` 
        <p v-if="???">
          <span>{{ 100文字目までの文字 }}</span
          ><span class="excess"
          ><a v-if="文字を隠す" @click="文字を隠す = false">[続きを読む]</a></span
          ><span v-if=" !文字を隠す ">{{ 隠していた文字 }}</span>
        </p>
        <p v-else>{{ teamItem.memo }}</p>
```` 
スクリプトの処理はこんな感じ

```` 
    // 続きを読む
    const excessMemo = computed<IExcessMemo>(() => {
      const maxLength = ???
      const isExcessMemo = ??? // [続きを読む]を出す条件
      let showMemo = ''
      let hiddenMemo = ''
      if (文字数が超えている場合) {
　　　　// 文字を切り分ける
        showMemo = props.teamItem.memo.???(0, ???)
        hiddenMemo = props.teamItem.memo.???(???)
      }
　　　文字数が超えていない場合はそのまま

      return {
        isExcessMemo,
        showMemo,
        hiddenMemo,
      }
    })

　　// 文字数が超えていた場合、[続きを読む]で文字を隠すかどうか
　　const state = reactive<IState>({
      showHiddenMemo: true,
    })
```` 


## 7. 

セリーグ画面、パリーグ画面のスライドアップ「注釈はこちら」の閉じるボタンの仕様を以下の通りにしてください。

閉じるボタンを押下したとき、スライドが閉じる、かつ「注釈はこちら」の部分がヘッダーに被らないように自動スクロールする

※他にも問題がありますが、9で対応してください。

## 8. 

セリーグ画面、パリーグ画面の画像が固定化されているので、それぞれの球団の画像が表示されるように修正してください。

画像は/assets以下にあります。

hint  NpmItem.vue内で修正可能。

https://ja.nuxtjs.org/docs/2.x/directory-structure/assets#%E7%94%BB%E5%83%8F%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB


### その他難問・正解つくれなかった泣

## 9. 

セリーグ画面、パリーグ画面のスライドアップが同じページの上部と下部に２つありますが、

下部の「注釈はこちら」の閉じるボタンを押下すると上部の注釈に自動スクロールしてしまう問題の解決策を考えてください。

## 10. 

トップ画面にスライダーのその他のオプションがなぜか動きません泣。追加してください。

https://github.surmon.me/vue-awesome-swiper/

https://www.webdesignleaves.com/pr/plugins/swiper_js.html

# from author

「Bour」は ymkn8crzによる Nuxt.js × Composiotion-API × Typescript 学習作品です。