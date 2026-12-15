Bu çalışmada, yüksek gerilim iletim hatlarında karşılaşılan dört ekipman arıza türünün (porselen
izolatör çatlağı, porselen izolatör fiziksel hasarı, porselen izolatör atlama izi ve iletken izolasyon
hasarı) görüntü tabanlı sınıflandırılması için ConvNeXt-Tiny ile ConvNeXt V2-Tiny mimarileri
karşılaştırılmıştır. Kullanılan veri kümesinde sağlam ekipman görüntüsü yer almadığından problem,
genel arıza tespiti yerine kusurlu olduğu bilinen ekipman görüntülerinde dört arıza türünün
ayrıştırılması olarak tanımlanmıştır. Resmi sxiong/Power-equipment-image-dataset deposunun İletim
Hattı Sınıflandırma (transmission line classification) alt kümesinden doğrulanan 10.016 görüntü
(6.874 eğitim, 1.140 doğrulama ve 2.002 test) üzerinde MD5 ve algısal özet (pHash) tabanlı veri
sızıntısı denetimi uygulanmıştır. Her iki model de aynı rastgelelik tohumu (seed=42), aynı
hiperparametreler ve aynı veri çoğullama adımlarıyla NVIDIA L4 GPU üzerinde 30 epoch eğitilmiştir.
Test kümesinde öz-denetimli ön eğitimli ConvNeXt V2-Tiny (fcmae_ft_in1k), %95,60 doğruluk,
%95,27 Macro-F1, %94,82 dengeli doğruluk (Balanced Accuracy) ve 0,2237 çapraz entropi kaybı elde
ederek denetimli ön eğitimli ConvNeXt-Tiny modelini (%95,25 doğruluk, %94,92 Macro-F1, %94,75
dengeli doğruluk, 0,2698 test kaybı) dört sınıfın tamamında F1-skoru bakımından geride bırakmıştır.
Eğitim kümesinde yakın kopyası bulunan 275 test görüntüsü dışarıda bırakıldığında (1.727 temiz test
örneği), ConvNeXt V2-Tiny&#39;nin Macro-F1 üstünlüğü +0,35 puandan +0,45 puana (%95,07&#39;ye karşı
%94,62) çıkmıştır. Buna karşılık Global Response Normalization (GRN) katmanlarının GPU bellek
trafiğini artırması nedeniyle ConvNeXt V2-Tiny&#39;nin eğitim süresi 2,14 kat uzamış (1.551,53 sn&#39;ye
karşı 725,86 sn) ve tekil çıkarım gecikmesi 6,096 ms&#39;den 8,979 ms&#39;ye yükselmiştir. İki modelde de
toplam hataların yaklaşık %70&#39;i porselen izolatör fiziksel hasarı (czjyz_ps) ile atlama izi (czjyz_sl)
sınıfları arasındaki görsel benzerlikten kaynaklanmıştır.
Anahtar Kelimeler: İletim hattı arıza sınıflandırması, porselen izolatör, ConvNeXt, ConvNeXt V2,
FCMAE, Global Response Normalization (GRN), Grad-CAM.
