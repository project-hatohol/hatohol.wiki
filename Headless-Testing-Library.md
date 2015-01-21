## Headlessテスト

* 安定志向ならCapybara (+ Poltergeist) + RSpec/test-unit
* JavaScriptのみでは
  - Casper.js http://casperjs.org 
    + Phantomjsのラッパー。Capybara風味のテストコードでフォーム入力をエミュレートできる。
  - 1.0も出ていてrunnerを差し替えられるKarma.js https://github.com/karma-runner/karma
    + テストはPhantomjsなどで書く。
    + Karma.jsを使うのはどちらかというとクロスブラウザテストを行いやすくする為のようだ。

## 所感

* Capybaraを選択すればよく使われているため実例も豊富だが、Rubyを書く事になる。
* 出来ればPhantomjs, Sinon.js, Jasmine, Mocha…とを組み合わせて違和感のないテスティングフレームワークを採用したい。
* 実は今入れているライブラリでも十分に書く事はできる？
* 使用するならメンテナンスコストを小さくできるテストを書けるフレームワークであると良い。

## その他

* casper.jsには画面キャプチャの機能があるようだ。
  * [Casperjs | capture()](http://docs.casperjs.org/en/latest/modules/casper.html?__hstc=260968850.3c6ad07a72c0abaf5d048fd07d8bc857.1421820833572.1421820833572.1421820833572.1&__hssc=260968850.1.1421820833573&__hsfp=1008523250#capture)
