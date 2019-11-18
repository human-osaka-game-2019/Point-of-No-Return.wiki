## PullRequestCheck
- [ ] 無関係なヘッダを include していないか
- [ ] h,cpp の最後が改行されているか
- [ ] h のinclude順は正しいか
```
h のinclude 順序
1.呼ばれているcpp と対応する.h  
2.空白 
3.C のシステムヘッダ
4.C++ のシステムヘッダ
5.空白
6.ほかのlib の.h
7.他の.h 
```
- [ ] DoxygenCommentは正しいか

[DoxgenComment](https://github.com/human-osaka-game-2019/Point-of-No-Return/wiki/DoxgenComment)

CommitCheck

- [ ] 行末の改行
- [ ] doxygenのコメント
- [ ] スペースの有無の統一
- [ ] 命名規則に沿っているか
- [ ] コミットメッセージ
- [ ] includeの順番

PushCheck
- [ ] コミットの分け方、メッセージ
- [ ] ビルドが通るか
- [ ] 動作確認

 


