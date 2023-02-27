# 対応gem
`	"turbo-rails"`
	`"stimulus-rails"`

# Turbo_drive
### 　特に記述する必要はなく、対応バージョン7のgemを入れていて
### 設定としてturbo.session.drive=falseにしなければ、標準的な動作として動くはず。
### Turbo Driveはlink click や form submissionをインターセプトして、
### 置換する範囲として<body></body>タグ内に読み込み範囲を限定している。

link 時
``// Select all links on the page``
``const links = document.querySelectorAll("a");``

``// Add a "click" event listener on each link to intercept the click``
``// and override the default behavior``
``links.forEach((link) => {``
    ``link.addEventListener("click", (event) => {``
            ``// Override default behavior``
            ``event.preventDefault()``
            ``// Convert the click on the link into an AJAX request``
            ``// Replace the current page's <body> with the <body> of the response``
            ``// and leave the <head> unchanged``
        ``}``
    ``)});``


form送信時
`// Select all forms on the page`
`const forms = document.querySelectorAll("form");`

`// Add a "submit" event listener on each form to intercept the submission`
`// and override the default behavior`
`forms.forEach((form) => {`
    `form.addEventListener("submit", (event) => {`
            `// Override default behavior`
            `event.preventDefault()`
            `// Convert the form submission into an AJAX request`
            `// Replace the current page's <body> with the <body> of the response`
            `// and leave the <head> unchanged`
        `}`
    `)});`

無効にしたい場合はformないしはlinkにdata-turbo="false"を書き込むか
application.jsに
Turbo.session.drive = false
を書き込むことで無効にできる。
Turbo driveのformレスポンスは必ずredirectする。

# Turbo_frame
turbo用のタグでレンダリング範囲を限定できる。
Ajaxで範囲を限定して更新を行う。
<turbo_frame <id=() ></ turbo_frame >

以下のタグで囲んだ部分に対して
タグ内でのformないしはtag外でdata_turbo_targetの[id]を指定して、submit
`<%= turbo_frame_tag  “[id]” %>`
`<% turbo_frame id="[id]"%>`


# turbo_stream
アクションメソッドからturbo_stream方式で出力することで、
　

# stimulus
 Rails7から推奨され、採用されているjsのライブラリ
以下のコマンドをたたくことでstimulusのコントローラーjsが追加される
標準では
 rails g stimulus [コントローラー名]
javascript/controller/[コントローラー名]_controller.jsが追加される

標準では以下のファイルに追加する。
app/javascript/controllers/index.js


`<div data-controller="hello">`
  `<!-- <input>をターゲット（操作対象のDOM）をとして指定する -->`
  `<input data-hello-target="name" type="text">`
  `<!-- アクションとイベントを紐付ける -->`
  `<!-- click時にhelloコントローラーのgreetアクションを実行する -->`
  `<button data-action="click->hello#greet">Greet</button>`
`</div>`
* コントローラー: data-controller属性の値とJavaScriptのファイル名が紐づく
* ターゲット: data-<コントローラー>-target属性の値とstatic targets = []で定義された値が紐づく
* アクション: data-action属性の値とメソッドが紐づく

