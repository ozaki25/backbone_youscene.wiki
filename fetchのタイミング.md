# fetchのタイミング
## 疑問点
* fetchするタイミングがわからない
 * 適当なとこでやるんじゃなくてルール付けしときたい
* そもそもうまくfetchできない

## 対応内容
* routerを使って振り分ける時にcontrollerの部分でfetchする
* fetchは非同期でデータを取りに行くので以下のようにレスポンスを待たないとデータを取得する前に後続の処理をしてしまうことがある
<pre>
blogs.fetch().done(fucntion() {
  console.log("fetch済みのblogs", blogs);
});
</pre>