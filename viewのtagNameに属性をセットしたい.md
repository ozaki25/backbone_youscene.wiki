## 疑問点
* tagNameが<a>のときにhrefを設定したかった
* idはid、classはclassNameでできるけどそれ以外はどうするのか

## 対応内容
* attributeを編集することで設定できた
* こんな感じ
<pre>
    tagName:  'a',
    className: 'list-group-item',
    attributes: function() {
      return {
        href: '#'
      }
    }
</pre>
https://github.com/marionettejs/backbone.marionette/issues/871