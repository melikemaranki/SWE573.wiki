These are examples of public tweets queried using the code below. Filtering and aggregation will be added to the code.

> 
Batuhan yine süper bir başarı elde etmiş 🚀 Çoook tebrikler @isidentical 👏 🎉

Python meraklılarından Batuhan'ı takip… https://t.co/klNNA0PSBP
Bu stratejinin yan etkisi, tüm Trump iktidarı boyunca olduğu gibi ülkenin kurumlarının zayıflaması. Artık hiçbir şe… https://t.co/HbQUzUk6nf
Bugün açıklanan işgücü istatiklerine yönelik görüşlerimi toparladığım bir yazı....
Yeni Veriler İşsizliğin Önemli B… https://t.co/rySAEXNbyL
Nerede bu millet kimsenin sesi çıkmıyor.

Herkes karda heralde yazan eden yok 😀
179 arrests spread across six countries.
500 kilograms of drugs seized.
$6.5 million in cash and cryptocurrency con… https://t.co/uwFSbulMjK
ABD seçimi için yıldırım yorum: 

"Hile" retoriği ile açılan davalar arasında dev fark var. Maksat tabana gaz ve de… https://t.co/8b5wzjHY60
RT @ankahabera: Ünye'de köylüler, maden arama sondajı yapan ekiplerin köyden ayrılışının ardından bölgeye giderek inceleme yaptılar. Nazım…
Vallahi..uzun zamandır takip ediyorum. @disk_arastirma istihdam ve yoksulluk istatiklerine yönelik en doğru bilgile… https://t.co/C8xC9h5oZn
RT @disk_arastirma: 4- İstihdamda düşüş devam ediyor!
İstihdam edilenlerin sayısı son 1 yılda 975 bin azaldı. https://t.co/vdm4AsOqbZ
RT @AS_Akat: Esas bakılması gereken gösterge: tarım-dışı özel sektör istihdamı (mevsim etkisi arındırılmış). Ağustos 2018'de 19.3 milyon; A…
Ve "hangisi daha iyi" yerine "hangisinden daha çok zevk aldın" deseniz, pek düşünmeden The Americans derdim. Yavaş… https://t.co/JzFqiCwAuj
Bu arada The Americans'ı da her fırsatta tavsiye etmeye devam ediyorum.

Ne kadar iyi olduğunu şöyle açıklayayım: B… https://t.co/1IPOJYrbEH
Dizi önerisi: Counterpart
> 

```
# Pass OAuth details to tweepy's OAuth handler
auth = tweepy.OAuthHandler(consumer_key, consumer_secret)
auth.set_access_token(access_token, access_token_secret)

api = tweepy.API(auth)

public_tweets = api.home_timeline()
for tweet in public_tweets:
 print(tweet.text)