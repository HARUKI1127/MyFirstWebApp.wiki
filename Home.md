① ブラウザがURLを叩く<br>
      ↓<br>
② Tomcat が受け取る （サーバー）<br>
      ↓
③ Tomcat が URL に対応する Servlet を探す
      ↓
④ Servlet の doGet() / doPost() が実行される
      ↓
⑤ Servlet が処理（DB接続、計算など）
      ↓
⑥ Servlet が JSP にデータを渡す（フォワード）
      ↓
⑦ JSP が HTML を作る
      ↓
⑧ Tomcat が HTML を返す
      ↓
⑨ ブラウザに表示される


