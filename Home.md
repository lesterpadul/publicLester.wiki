
# NC-305

### クレジット認証

- テレコムへ送信するパラメータからrebill_param_idを外す
  - PaymentController.php t_start()の$telecom->setParams()へのrebill_param_idを消す

- 認証完了時にcredit_dayに当日(date('d'))を更新する
  - __(usersにcredit_dayを追加する)__
  - PaymentTereController.php result() `if ($courseMaster['kbn']==1)` 内でusers.credit_dayをアップデートする
    - 1日〜27日の場合はそのまま登録、28日〜31日の場合は28日で登録

### 従量決済(cron) request処理

- 毎時2時にcron処理を実行する
- users where status=1 and credit_day=date('d') and charge_flg=1 のデータをループする
  - 決済履歴（今月の決済履歴を取得：payments where pay_kbn=1 and user_id=users.id and DATE_FORMAT(created, '%Y%m')={YYYYMM}）の存在チェック
  - テレコムにデータをポストする
      - URL : https://secure.telecomcredit.co.jp/inetcredit/secure/cont.pl
      - param : client_id=00309
      - sendid : users.hash16
      - money : 5000 (?)
      - ※ /lib/Vender/telecomcheckout.php 参考

### 従量決済(reponse)

    file : paymentTereController.php
    action : payperuser();


- 決済の成否をチェック
  - パラメータのsendidから会員情報を取得する
     - users where hash16={パラメータ.sendid}
  - 決済が成功した時
     - 決済履歴を追加
         - kbn=1
         - user_id=users.id
         - credit_date=date('YmdHis')
         - ammount={金額}
  - 決済が失敗した時
     - users.charge_flg=0に更新
     - その次、どうしよう？メールでお知らせ？

### 未決済チェック(cron)

- 毎日3時にcron処理を実行する
- users where status=1 and charge_flg=1 のデータをループする
  - 33日以内に決済履歴データがない場合(payments where kbn=1 and user_id=users.id and created<=date('Ymd000000', strtotime("-33days", time()))
     - アラートメールを[info@nativecamp.net]に送る
         - 件名・本文は未定


### 退会時にテレコム会員を退会しない

    file : AccountDeactivationController.php
    action : confirm()

- confirm()最後で`return $this->redirect('/payment/deactivation/');`にリダイレクトしているのをaction()にリダイレクトする

---

### DB更新

    alter table `users` add `credit_day` int(2) after charge_flg;

##no need 
    create table `payperuse_logs` (
      `id` int(11) not null primary key auto_increment,
      `kbn` int(1) not null comment "1:月額 2:ポイント"
      `user_id` int(11) not null,
      `credit_date` datetime,
      `ammount` int(7) default 0,
      `created` datetime,
      `modified` datetime,
      `created_ip` varchar(20),
      `modified_ip` varchar(20)
    );