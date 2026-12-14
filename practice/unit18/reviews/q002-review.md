# Unit 18 / Q002 レビュー

合格。出力順は A → B → D → C。B は run() の呼び出し直後に同期的に表示され、run は await で一時停止する。

await が待つ式（ここでは Promise.resolve()）はその場で評価される。await より後の処理を再開するのが microtask なので、呼び出し元の同期処理である D が先に表示される。
