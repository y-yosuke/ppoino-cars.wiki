ブラウザ Chrome で SimScale の3Dグラフィックスが X3DOM のエラーで表示されないことがあった．


＜トラブル環境＞

- MacBook Air (13-inch, Mid 2011)
  - https://support.apple.com/kb/sp683?locale=ja_JP&viewlocale=ja_JP
- OS X 10.9.5
- Chrome 54.0.2840.59 (64-bit)


＜対策＞

- 設定でハードウェアアクセラレーションを有効に
- chrome://flags で #ignore-gpu-blacklist を有効に


＜参考＞

- http://stackoverflow.com/questions/15141974/does-webgl-work-on-chrome-on-a-mac
- http://8570w.blogspot.jp/2016/02/google-chrome.html