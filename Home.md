# 処理概要
入退室ログから出勤・退勤・勤務時間を出力します。  
# 入力ファイル
「ログデータ」フォルダ内の「YYYYMM」フォルダに格納されているファイルを全て入力ファイルとします。  
「YYYYMM」は処理日の前月です。2019/9/10に処理を実行した場合、「201908」のフォルダが対象になります。  
![am_input_dir](https://user-images.githubusercontent.com/24307469/64835860-a828f780-d622-11e9-91a8-32d128728f80.png)  
# 出力ファイル
「ログデータ」フォルダ内の「YYYYMM」フォルダに「YYYYMM.csv」という名称で出力します。  
「YYYYMM」は入力ファイルのフォルダと同一です。  
# 使用方法
Codeタブの「Download ZIP」をクリックし、ダウンロードされたZIPファイルの中の「attendance_management-master」フォルダをARONASの「ログデータ」フォルダのある場所にコピーしてください。
![am_input_dir](https://user-images.githubusercontent.com/24307469/64840960-3fe51080-d638-11e9-998c-63e5bc6652f2.png)  
  
![am_download](https://user-images.githubusercontent.com/24307469/64842262-9fddb600-d63c-11e9-9aa8-809afeae9391.png)  
  
R Studioを起動し、メニューのFile - New projectを選択してください。  
![am_R_new_proj](https://user-images.githubusercontent.com/24307469/64830624-6bea9c80-d60c-11e9-9d57-ab97623cb197.png)  
  
Existing Directoryを選択し、Project working directoryに「attendance_management-master」フォルダを指定してCreate Projectをクリックしてください。  
![am_dir](https://user-images.githubusercontent.com/24307469/64842531-6ce7f200-d63d-11e9-9ad6-2d38101773af.png)  
  
R StudioのメニューのFile - Open Fileを選択し、「attendance_management.R」を開いてください。  
![am_openfile](https://user-images.githubusercontent.com/24307469/64831400-79098a80-d610-11e9-8d33-4d8c4088f209.png)  
  
「Sourse」をクリックすると処理が実行されます。  
![am_source](https://user-images.githubusercontent.com/24307469/64832532-4ada7980-d615-11e9-8f83-52d6b71f5d04.png)  
  
画面左下のコンソールに「>」だけの行が表示されたら処理完了です。
![am_console](https://user-images.githubusercontent.com/24307469/64834426-c5f35e00-d61c-11e9-8aba-b2dbee8fd4de.png)  