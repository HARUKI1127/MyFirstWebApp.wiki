① ブラウザがURLを叩く<br>
      ↓<br>
② Tomcat が受け取る （サーバー）<br>
      ↓<br>
③ Tomcat が URL に対応する Servlet を探す<br>
      ↓<br>
④ Servlet の doGet() / doPost() が実行される<br>
      ↓<br>
⑤ Servlet が処理（DB接続、計算など）<br>
      ↓<br>
⑥ Servlet が JSP にデータを渡す（フォワード）<br>
      ↓<br>
⑦ JSP が HTML を作る<br>
      ↓<br>
⑧ Tomcat が HTML を返す<br>
      ↓<br>
⑨ ブラウザに表示される


