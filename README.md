# TutorAI 接続手順

この文書は公開手順です。ページの閲覧にログインは不要です。

1. このアカウントの保護された設定に登録済みの TutorAI 接続先と通信資格を使います。証明書を検証し、別の接続先への転送は許可しません。設定がない場合は送信しません。資格情報を会話や URL に書かず、生徒を指定しません。
2. 初回は TutorAI に POST /v1/muse/profile を本文なしで送ります。200 応答の release が phase1-setup-v1、profile が approved-tutorai-child なら、その設定を本人用として保存します。
3. 新しい会話では同じ接続で GET /v1/muse/profile を実行し、保存した release と profile が応答と一致することを確認します。初回の POST は繰り返しません。

接続の記録は TutorAI 側に残ります。文書の閲覧や会話の返事だけでは接続は成立しません。