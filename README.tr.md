# gql-api

[English](README.md) · **Türkçe**

PostgreSQL üzerinde bir GraphQL API (2020): Apollo Server, parametreli SQL, istek başına DataLoader'lar ve JWT ile kimlik doğrulama.

> **Durum:** Arşivlendi. 2020 tarihli deneme; kayıt için duruyor, artık geliştirilmiyor.

Mart 2020'de, [graphql-dataloader](https://github.com/furkancelik/graphql-dataloader)'dan birkaç gün sonra, aynı kullanıcılar / gönderiler API'sini PostgreSQL üzerinde kurmak için yazdım. Sonradan da kullandığım düzen burada başladı: her tip için şemasını, sorgularını, mutation'larını ve alan resolver'larını tutan bir klasör; hepsi açılışta otomatik birleştiriliyor. İlk commit bellek içi bir kitap / yazar örneğinden başladı, ikincisi onu kullanıcılar ve gönderilerle değiştirdi.

## Özellikler
- `register` ve `login`: şifreler PostgreSQL içinde `pgcrypto` ile hash'leniyor (`crypt` + `gen_salt('bf')`); ikisi de 24 saat geçerli bir JWT döndürüyor.
- Token Apollo context'inde doğrulanıyor; `updateProfile` ve `createPost` token istiyor.
- `users`, `user(id)`, `posts`, `post(id)` sorguları.
- `User.posts` ve `Post.user`, istek başına oluşturulan DataLoader'larla toplanıyor (`= ANY(...)` sorguları, sonuçlar anahtar sırasıyla dönüyor).
- Bütün SQL `sql-template-strings` ile kuruluyor; değerler sorgu parametresi olarak gidiyor.
- Apollo tracing açık.

## Kullanılan teknolojiler
- Node.js (CommonJS), Express 4, apollo-server-express 2.11, graphql 14
- @graphql-toolkit/file-loading ve schema-merging 0.9
- pg 7.18, sql-template-strings 2.2, dataloader 2.0, jsonwebtoken 8.5

## Proje yapısı
```text
server.js       # Express + Apollo Server; graphql/ altındaki tüm *.graphql ve *.js dosyalarını yükler
lib/
  db.js         # PostgreSQL istemcisi
  Token.js      # JWT imzalama / doğrulama
dataLoaders/    # istek başına users ve posts loader'ları
graphql/
  User/         # type.graphql, query.js, mutation.js, user.js (alan resolver'ları)
  Post/         # type.graphql, query.js, mutation.js, post.js
```

## Yerelde çalıştırma
Repoda SQL şeması yok. Sorgulara göre veritabanında `pgcrypto` eklentisi ve iki tablo gerekiyor:
- `users`: `id`, `full_name`, `username`, `email`, `password`
- `posts`: `id`, `title`, `description`, `user` (yazarın `users.id` değeri)

Bağlantı ayarları `lib/db.js`'te; `PORT` ve `SECRET_KEY` (JWT anahtarı) `.env`'den geliyor.
```bash
yarn install
yarn dev   # nodemon server.js
```
GraphQL Playground: `http://localhost:4000/graphql`.

> 2020'de Apollo Server 2 ve pg 7 için yazıldı; güncel sürümlerde çalışması için büyük olasılıkla güncelleme gerekir. Üretime hazır hâle hiç getirilmedi; örneğin JWT'nin içine şifre hash'i dahil kullanıcı satırının tamamı konuyor.

## Mimari ailesi

2018-2020 arasında siteleri bir GraphQL API + React yönetim paneli mimarisi üzerine kurdum ve bu mimariyi sürekli geliştirdim. GitHub'a giren sürümler şunlar:

| Yıl | Repo | Rol | Öne çıkan teknoloji |
| --- | --- | --- | --- |
| 2018 | [cms](https://github.com/furkancelik/cms) | Yönetim paneli (CMS başlangıcı) | React 16, MobX 4, AdminLTE 2 |
| 2019 | [graphql-boilerplate](https://github.com/furkancelik/graphql-boilerplate) | API başlangıç şablonu | Apollo Server (Express), Mongoose, bcrypt, JWT |
| 2019 | [react-admin-v0.1](https://github.com/furkancelik/react-admin-v0.1) | Yönetim paneli | AdminLTE 3, Apollo Client hooks, JWT ile giriş |
| 2020 | [graphql-dataloader](https://github.com/furkancelik/graphql-dataloader) | Deneme | MongoDB sürücüsü, DataLoader, N+1 sorgu sayımı |
| 2020 | [gql-api](https://github.com/furkancelik/gql-api) | API | PostgreSQL, DataLoader, JWT, şema birleştirme |
| 2020 | [graphql-api-mongodb](https://github.com/furkancelik/graphql-api-mongodb) | API | Mongoose, DataLoader, JWT, dosya yükleme |
| 2020 | [react-admin](https://github.com/furkancelik/react-admin) | Yönetim paneli | Apollo Client, React Bootstrap, dosya yöneticisi |

`gql-api`, `graphql-api-mongodb`'nin PostgreSQL'li öncülü: iki hafta sonra sunucusunu, klasör düzenini ve DataLoader kurulumunu kopyalayıp `pg` yerine Mongoose koydum. Ailede DataLoader'ın doğru kurulduğu ilk API de bu.
