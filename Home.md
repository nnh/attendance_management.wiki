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
Codeタブの「Clone or download」をクリックし、URLをコピーしてください。
![am_clone_cp](https://user-images.githubusercontent.com/24307469/64830541-eb2ba080-d60b-11e9-9659-52a7544083e1.png)  
  
R Studioを起動し、メニューのFile - New projectを選択してください。  
![am_R_new_proj](https://user-images.githubusercontent.com/24307469/64830624-6bea9c80-d60c-11e9-9d57-ab97623cb197.png)  
  
Version Control - Git を選択し、「Repository URL」にコピーしたURLを貼り付けてください。  
Project directory nameは自動で設定されます。  
「Create project as subdirectory of」はARONASの「ログデータ」フォルダのある場所を指定してください。  
![am_repo_url](https://user-images.githubusercontent.com/24307469/64830712-e9aea800-d60c-11e9-9712-1619836a9e9f.png)  
  
Create Projectをクリックすると「ログデータ」フォルダと同じ場所に「attendance_management」フォルダがダウンロードされます。  
![am_create_proj](https://user-images.githubusercontent.com/24307469/64831110-195eaf80-d60f-11e9-96b3-d228b5ceabda.png)  
  
R StudioのメニューのFile - Open Fileを選択し、「attendance_management.R」を開いてください。  
![am_openfile](https://user-images.githubusercontent.com/24307469/64831400-79098a80-d610-11e9-8d33-4d8c4088f209.png)  
  
「Sourse」をクリックすると処理が実行されます。  
![am_source](https://user-images.githubusercontent.com/24307469/64832532-4ada7980-d615-11e9-8f83-52d6b71f5d04.png)  
  
画面左下のコンソールに「>」だけの行が表示されたら処理完了です。
![am_console](https://user-images.githubusercontent.com/24307469/64834426-c5f35e00-d61c-11e9-8aba-b2dbee8fd4de.png)  