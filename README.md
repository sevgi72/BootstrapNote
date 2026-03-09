# BootstrapNote
Bootstrap Notes
COLORS
primary-mavi
success-yasil
danger-qirmizi
warning-sari
info-aciq mavi
light-ag
dark-qara

kod:
<p class="text-warning">Bu yazı sarı rəngdədir.</p>

<div class="bg-danger text-white">Bu qutunun fonu qırmızı, yazısı ağdır.</div>



Tonlama da ede bilerik 
$colors: (
  "blue":       $blue,
  "indigo":     $indigo,
  "purple":     $purple,
  "pink":       $pink,
  "red":        $red,
  "orange":     $orange,
  "yellow":     $yellow,
  "green":      $green,
  "teal":       $teal,
  "cyan":       $cyan,
  "black":      $black,
  "white":      $white,
  "gray":       $gray-600,
  "gray-dark":  $gray-800
);

1. Getting Started (Başlanğıc)
Veb saytınıza Bootstrap-ı necə əlavə edəcəyinizi öyrədir.

Introduction: Kitabxananın əsasları və sürətli qoşulma qaydaları.

Download: Lazımi faylları kompüterinizə necə yükləməli olduğunuzu göstərir.

Webpack / Parcel / Vite: Layihənizi idarə edən müasir paketləmə proqramları ilə Bootstrap-ı necə birləşdirməli olduğunuzu izah edir.

Accessibility: Saytınızın hər kəs (məsələn, görmə qabiliyyəti zəif olanlar) üçün əlçatan olması üçün məsləhətlər.

2. Customize (Fərdiləşdirmə)
Bootstrap-ın standart rənglərini və üslublarını öz zövqünüzə uyğun dəyişmək üçündür.

Sass: Dizaynı kökündən (dəyişənlər vasitəsilə) dəyişmək üçün istifadə olunan CSS texnologiyası.

Color / Color modes: Rəng palitraları və Qaranlıq/İşıqlı (Dark/Light) rejim tənzimləmələri.

CSS variables: CSS dəyişənləri ilə dizayna müdaxilə etmək.

3. Components (Komponentlər)
Veb saytlarda gördüyünüz hazır dizayn elementləri:

Accordion: Klikləyəndə aşağı doğru açılan sual-cavab bölmələri.

Alerts: Uğurlu əməliyyat və ya xəta mesajları çıxan rəngli qutular.

Badge: Bildiriş saylarını və ya etiketləri göstərən kiçik ikonlar (məsələn, "Yeni" yazısı).

Buttons / Button group: Hazır dizaynlı düymələr və onların yan-yana düzülüşü.

Card: İçində şəkil, başlıq və mətn olan şık məlumat qutuları.

Carousel: Şəkillərin avtomatik sürüşdüyü (slayder) bölmələr.

Dropdowns: Klikləyəndə aşağı açılan menyular.

Modal: Səhifənin ortasında açılan (pop-up) pəncərələr.

Navbar: Saytın ən yuxarısında yerləşən naviqasiya (menyu) çubuğu.

Offcanvas: Adətən mobil versiyalarda yandan açılan yan menyular.

Pagination: Səhifələmə (1, 2, 3... kimi səhifə nömrələri).

Popovers / Tooltips: Bir elementin üzərinə gələndə çıxan kiçik köməkçi məlumat qutuları.

Spinners: Səhifə yüklənərkən fırlanan ikonlar.


kodlar :
2. Düymələr (Buttons)
Düymə yaratmaq üçün btn ana class-ını və yanına rəng class-ını yazmaq lazımdır.

HTML
<button type="button" class="btn btn-primary">Əsas Düymə</button>
<button type="button" class="btn btn-success">Yadda Saxla</button>
<button type="button" class="btn btn-warning">Diqqət!</button>
<button type="button" class="btn btn-outline-danger">Kənarları Qırmızı Düymə</button>
3. Alerts (Bildirişlər)
İstifadəçiyə mesaj göstərmək üçün istifadə olunur.

HTML
<div class="alert alert-success">
  Əməliyyat uğurla tamamlandı!
</div>

<div class="alert alert-warning">
  Ehtiyatlı olun, bu sahəni boş qoymayın.
</div>
4. Badge (Nişanlar)
Kiçik etiketlər və ya bildiriş sayları üçün istifadə olunur.

HTML
<h3>Mesajlar <span class="badge bg-secondary">4</span></h3>
<span class="badge rounded-pill bg-info text-dark">Yeni Məhsul</span>
5. Cards (Kartlar)
Məzmunu (şəkil, başlıq, mətn) bir qutuya yığmaq üçün ən ideal yoldur.

HTML
<div class="card" style="width: 18rem;">
  <img src="sekil.jpg" class="card-img-top" alt="...">
  <div class="card-body">
    <h5 class="card-title">Məhsul Adı</h5>
    <p class="card-text">Bu məhsul haqqında qısa məlumat buraya yazılır.</p>
    <a href="#" class="btn btn-primary">Satın Al</a>
  </div>
</div>
6. Spinners (Yüklənmə İkonları)
Səhifənin yükləndiyini göstərmək üçün.

HTML
<div class="spinner-border text-primary" role="status">
  <span class="visually-hidden">Yüklənir...</span>
</div>

1. Offcanvas (Yandan açılan menyu)
Bu, adətən mobil saytlarda menyu düyməsinə basanda soldan və ya sağdan çıxan panellerdir.

HTML
<button class="btn btn-primary" type="button" data-bs-toggle="offcanvas" data-bs-target="#menyuSaga">
  Menyunu Aç
</button>

<div class="offcanvas offcanvas-start" tabindex="-1" id="menyuSaga">
  <div class="offcanvas-header">
    <h5 class="offcanvas-title">Başlıq</h5>
    <button type="button" class="btn-close" data-bs-dismiss="offcanvas"></button>
  </div>
  <div class="offcanvas-body">
    Bura istədiyiniz linkləri və ya mətni yaza bilərsiniz.
  </div>
</div>
2. Accordion (Açılıb-bağlanan panellər)
Sual-cavab (FAQ) bölmələri üçün idealdır. Birini açanda digəri avtomatik bağlanır.

HTML
<div class="accordion" id="sualCavab">
  <div class="accordion-item">
    <h2 class="accordion-header">
      <button class="accordion-button" type="button" data-bs-toggle="collapse" data-bs-target="#sual1">
        Sual #1
      </button>
    </h2>
    <div id="sual1" class="accordion-collapse collapse show" data-bs-parent="#sualCavab">
      <div class="accordion-body">
        Bu birinci sualın cavabıdır.
      </div>
    </div>
  </div>
</div>
3. Modal (Pop-up pəncərə)
İstifadəçiyə vacib bir məlumat göstərmək və ya təsdiq almaq üçün ekranın ortasında açılan pəncərədir.

HTML
<button type="button" class="btn btn-danger" data-bs-toggle="modal" data-bs-target="#silmeModali">
  Məlumatı Sil
</button>

<div class="modal fade" id="silmeModali" tabindex="-1">
  <div class="modal-dialog">
    <div class="modal-content">
      <div class="modal-header">
        <h5 class="modal-title">Əminsiniz?</h5>
        <button type="button" class="btn-close" data-bs-dismiss="modal"></button>
      </div>
      <div class="modal-body">
        Bu məlumatı silmək istədiyinizdən əminsiniz?
      </div>
      <div class="modal-footer">
        <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Ləğv et</button>
        <button type="button" class="btn btn-danger">Bəli, Sil</button>
      </div>
    </div>
  </div>
</div>
4. Progress (Yüklənmə faizi)
İşin neçə faiz tamamlandığını göstərmək üçün.

HTML
<div class="progress" role="progressbar">
  <div class="progress-bar bg-success" style="width: 75%">75% Tamamlandı</div>
</div>
5. Breadcrumb (Naviqasiya yolu)
İstifadəçinin saytın hansı dərinliyində olduğunu göstərir (məsələn: Ana səhifə > Məhsullar > Telefonlar).

HTML
<nav aria-label="breadcrumb">
  <ol class="breadcrumb">
    <li class="breadcrumb-item"><a href="#">Ana Səhifə</a></li>
    <li class="breadcrumb-item"><a href="#">Kitablar</a></li>
    <li class="breadcrumb-item active">Bədii Ədəbiyyat</li>
  </ol>
</nav>
Sənə ən çox istifadə olunan və saytın "onurğa sütunu" sayılan bu üç vacib komponentin həm izahını, həm də tam hazır kodlarını təqdim edirəm.

1. Navbar (Naviqasiya menyusu)
Saytın ən yuxarısında yerləşən, loqo və keçid linklərini saxlayan hissədir. Bootstrap-ın Navbar-ı responsive-dir, yəni telefonlarda avtomatik olaraq "hamburger menyu" (üç xətt) formasına düşür.

HTML
<nav class="navbar navbar-expand-lg navbar-dark bg-dark">
  <div class="container-fluid">
    <a class="navbar-brand" href="#">Mənim Saytım</a>
    <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#anaMenyu">
      <span class="navbar-toggler-icon"></span>
    </button>
    
    <div class="collapse navbar-collapse" id="anaMenyu">
      <ul class="navbar-nav me-auto mb-2 mb-lg-0">
        <li class="nav-item"><a class="nav-link active" href="#">Ana Səhifə</a></li>
        <li class="nav-item"><a class="nav-link" href="#">Xidmətlər</a></li>
        <li class="nav-item"><a class="nav-link" href="#">Əlaqə</a></li>
      </ul>
      <form class="d-flex">
        <input class="form-control me-2" type="search" placeholder="Axtar...">
        <button class="btn btn-outline-success" type="submit">Axtar</button>
      </form>
    </div>
  </div>
</nav>
2. Modal (Pop-up pəncərə)
İstifadəçini saytdan ayırmadan ona əlavə məlumat göstərmək və ya təsdiq almaq üçün ekranın tam ortasında açılan pəncərədir.

HTML
<button type="button" class="btn btn-primary" data-bs-toggle="modal" data-bs-target="#melumatModali">
  Məlumatı Gör
</button>

<div class="modal fade" id="melumatModali" tabindex="-1">
  <div class="modal-dialog">
    <div class="modal-content">
      <div class="modal-header">
        <h5 class="modal-title">Bildiriş</h5>
        <button type="button" class="btn-close" data-bs-dismiss="modal"></button>
      </div>
      <div class="modal-body">
        Bu pəncərə ekranın ortasında açılır və arxa fonu qaraldır.
      </div>
      <div class="modal-footer">
        <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Bağla</button>
        <button type="button" class="btn btn-primary">Yadda saxla</button>
      </div>
    </div>
  </div>
</div>
3. Offcanvas (Yandan çıxan panel)
Bu komponent Modal-a bənzəyir, amma ekranın ortasında deyil, adətən soldan və ya sağdan sürüşərək çıxır. Müasir mobil tətbiqlərdəki menyulara bənzəyir.

HTML
<button class="btn btn-warning" type="button" data-bs-toggle="offcanvas" data-bs-target="#yanMenyu">
  Profil Parametrləri
</button>

<div class="offcanvas offcanvas-start" tabindex="-1" id="yanMenyu">
  <div class="offcanvas-header">
    <h5 class="offcanvas-title">İstifadəçi Paneli</h5>
    <button type="button" class="btn-close text-reset" data-bs-dismiss="offcanvas"></button>
  </div>
  <div class="offcanvas-body">
    <p>Burada profil məlumatlarını və ya əlavə tənzimləmələri göstərə bilərsiniz.</p>
    <ul class="list-group">
      <li class="list-group-item">Hesabım</li>
      <li class="list-group-item">Təhlükəsizlik</li>
      <li class="list-group-item text-danger">Çıxış</li>
    </ul>
  </div>
</div>
---Diqqət yetirilməli məqam:---
Bu kodların (xüsusilə düymələrin kliklənməsi) işləməsi üçün HTML faylının ən aşağısında ( </body> etiketindən dərhal əvvəl) Bootstrap-ın JavaScript linkini əlavə etməlisən:

HTML
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.
