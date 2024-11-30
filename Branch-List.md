| ブランチ名 | 親ブランチ | 更新日        | 概要                                                  | 差分 |
| ----- | ----- | ---------- | ------------------------------------------------------- | ---------------- |
| main  | -     | 2024/11/01 | 最低限の環境構築(poetry使用)とdjangoのプロジェクト作成まで実施                  |  |
| feat/main2 | main  | 2024/11/02 | DBをpostgreSQLに変更<br>設定ファイル修正(logging, 言語)<br>フォーマッターの導入 |  |
| feat/add_sample_app_project | feat/main2  | 2024/11/03 | プロジェクト:sample_appを追加(`python manage.py startapp sample_app`実行だけ) | [MR](https://github.com/haribote-prog/django_basic/pull/1/files) |
| feat/add_sample_app_project2 | feat/add_sample_app_project  | 2024/11/03 | sample_app用に設定追加 | [MR](https://github.com/haribote-prog/django_basic/pull/2/files) |
| feat/add_diary_sample | feat/add_sample_app_project2  | 2024/11/30 | diaryのモデル追加したサンプルコード | [MR](https://github.com/haribote-prog/django_basic/pull/3) |
