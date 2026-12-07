# tech-radar chart degisiklik kaydi

Surum kurali (SemVer): uyumsuz values/sablon degisikligi **MAJOR**, yeni istege bagli
deger veya bilesen **MINOR**, davranisi degistirmeyen duzeltme **PATCH**. Chart
dizinindeki her degisiklik `Chart.yaml` `version`'ini artirir ve buraya `## [surum]`
basligi ekler; CI (`scripts/chart_surum_kontrol.sh`) bunu zorlar. `appVersion`
uygulama imajinin etiketidir (CalVer `YYYY.M.N`).

## [3.2.1] - 2026-12-07 — appVersion 2026.12.1

Yalniz `appVersion` yukseltmesi; sablon ve values degismedi (render farki yalniz imaj etiketi ve `helm.sh/chart`).
3.0.0-3.2.0 etiketlenmemisti; K8s 2.2.1'den dogrudan buraya gecer: 3.0.0 yukseltme notu gecerlidir
(`config.app.geminiCveReserve` kalkti). Yukseltme sirasi: migration hook'u once calisir (0016-0019; 0019 haber
tarihlerini duzeltir, tek seferlik veri gocu).

Uygulama 2026.12.1 = main (2026-10-14 sonrasi): ceviri saglamlastirma ve Gemini onceliklendirme/paketleme/yedek zinciri
(PR #77-#81, #102-#104, #111, #115, #116, #119), worker eszamanliligi 2 (#82), saglik seridinde ceviri kuyrugu (#83),
CVE sablon basliklari ve CWE tekillestirme (#84, #110), pip hash sabitleme (#88), rapor XSS duzeltmesi (#92),
zafiyet odakli Genel Bakis, koyu tema, sunucu tarafi filtre/siralama/sayfalama, Gundem, tekil kayit baglantisi ve
arama (#93, #94, #105-#109, #117, #120), var olan CVE'lerin guncellenmesi + NVD sayfalama + KEV onceligi (#114),
yazim yarisi/Redis yedek donusu/haber tarihi (#118), redis-py 6.4.0 + `celery[redis]` (kombu 5.7 broker uyumu, #139)
ve Dependabot guncellemeleri (Django 5.2.19, celery 5.7.0).

## [3.2.0] - 2026-11-03 — appVersion 2026.10.3

Yeni istege bagli values: ucretsiz yedek ceviri zinciri (spec
`docs/superpowers/specs/2026-11-02-ceviri-yayma-design.md` G6/G7). Hepsi bos/kapali gelir; mevcut kurulumlar degismeden calisir.
Yukseltme sirasi: once `python manage.py migrate` (migration 0017, yalniz secenek listesi; PostgreSQL'de islem yok), sonra kod.

### Eklenenler
- `secrets.openrouterApiKey` (`""`) -> Secret `OPENROUTER_API_KEY`, `secrets.deeplApiKey` (`""`) -> `DEEPL_API_KEY`. Pod'larda `optional: true`; `existingSecret` bu anahtarlari tasimiyorsa pod yine acilir.
- `config.app.geminiFallbackModel` (`""`) -> `GEMINI_FALLBACK_MODEL` ve `config.app.geminiFallbackDailyBudget` (`"450"`) -> `GEMINI_FALLBACK_DAILY_BUDGET`: Gemini ikinci model.
- `config.app.openrouterModel` (`""`, adi `:free` ile bitmeli) -> `OPENROUTER_MODEL`, `openrouterDailyBudget` (`"50"`) -> `OPENROUTER_DAILY_BUDGET`, `openrouterMinInterval` (`"4"`) -> `OPENROUTER_MIN_INTERVAL`.
- `config.app.deeplMonthlyChars` (`"450000"`) -> `DEEPL_MONTHLY_CHARS`: DeepL API Free aylik karakter butcesi.

## [3.1.0] - 2026-11-03 — appVersion 2026.10.3

Yeni istege bagli values: Gemini paket cevirisi sinirlari (spec
`docs/superpowers/specs/2026-11-02-ceviri-yayma-design.md` G5). Varsayilanlar kodla ayni; mevcut kurulumlar degismeden calisir.

### Eklenenler
- `config.app.geminiBatchChars` (`"10000"`) -> ConfigMap `GEMINI_BATCH_CHARS`: bir Gemini isteginde paketlenen kayitlarin toplam karakter siniri.
- `config.app.geminiBatchMax` (`"15"`) -> ConfigMap `GEMINI_BATCH_MAX`: bir pakette en fazla kayit sayisi.

## [3.0.0] - 2026-11-02 — appVersion 2026.10.3

Geriye uyumsuz values degisikligi: CVE Gemini rezervi uygulamadan kalkti
(spec `docs/superpowers/specs/2026-11-02-ceviri-yayma-design.md` G3; oncelik artik `BOLUMLER` sirasidir).

### Yukseltme notu (2.2.1 -> 3.0.0)
- `config.app.geminiCveReserve` kalkti; ConfigMap'te `GEMINI_CVE_RESERVE` uretilmez. Override eden kurulumda deger
  yok sayilir (uygulama okumaz).

### Degisenler
- `config.app.geminiDailyBudget` varsayilani `"400"` -> `"450"` (kod varsayilaniyla ayni; ucretsiz katman 500 RPD).

## [2.2.1] - 2026-10-14 — appVersion 2026.10.3

Yalniz `appVersion` yukseltmesi; sablon ve values degismedi (render farki yalniz imaj etiketi ve `helm.sh/chart`).
Uygulama 2026.10.3 = main (bakim dalgasi 2026-10): 48 kaynak + kaynak sagligi + django-axes + logging (PR #57-#59),
takili tur/XSS/nginx/zehirli kayit (PR #60), worker acilisinda takili FetchRun kapatma (PR #61), haftalik guvenlik
ozeti (PR #62), kaynak turu 2 (47 kaynak, kadans farkindalikli sessizlik; PR #68), Vitest (PR #69), anonim
`/api/saglik/` ucu ve saglik seridi (PR #70), cevrilmemis kayit rozeti + admin sifirlama eylemi (PR #71), v1
throttle'in ortamdan gevsetilmesi (`V1_THROTTLE_*`, yalniz DAST; bozuk bicim acilista reddedilir), ruff duzeltmeleri
(PR #72). K8s ortaminda `secrets.githubToken/nvdApiKey` hala bos (optional).

## [2.2.0] - 2026-10-08 — appVersion 2026.10.2

Yeni istege bagli degerler; varsayilanlarla render farki yalniz ConfigMap'teki yeni anahtarlar (koddaki
varsayilanlarla ayni) ve Secret'teki iki bos anahtar. Uygulama kodu (main) 2026.10.2 imajindan ileridedir:
48 kaynak, kaynak sagligi, django-axes, logging; imaj yerelde derlenir (surum/etiket yok, ADR-0008 kapsami).

### Eklenenler
- `secrets.githubToken`, `secrets.nvdApiKey` (`""`): GitHub ve NVD API anahtarlari. Pod env'inde `optional: true`
  ile baglanir; `secrets.existingSecret` bu anahtarlari tasimiyorsa pod yine acilir.
- `config.app.logLevel` (`INFO`), `config.app.logFormat` (`text` | `json`).
- `config.app.sourceSilentRuns` (`4`): `/api/v1/status/` `silent_sources` esigi.
- `config.app.celeryTaskSoftTimeLimit` (`1500`), `config.app.celeryTaskTimeLimit` (`1800`).
- `config.app.axesFailureLimit` (`5`), `config.app.axesCooloffMinutes` (`30`): admin giris kilidi.

### Not
- django-axes tablolari migration Job'u ile gelir; `migration.mode=argocd`'de Sync hook'u kapsar.

## [2.1.1] - 2026-10-08 — appVersion 2026.10.2

Yalniz `appVersion` yukseltmesi; sablon ve values degismedi (render farki yalniz imaj etiketi ve `helm.sh/chart`).
Uygulama 2026.10.2: guvenlik basliklari (django-csp ile CSP, Permissions-Policy, CORP/COEP, WhiteNoise
`Access-Control-Allow-Origin: *` kapali, Swagger UI SplitView; PR #55), `source-map-js` 1.2.2 (PR #52).
Imajlar yerelde derlenir: `teknoloji-haberleri-{api,frontend}:2026.10.2`.

## [2.1.0] - 2026-10-04 — appVersion 2026.10.1

GitOps (Argo CD) ve chart disi secret yonetimi (Vault Secrets Operator) icin istege bagli degerler
([ADR-0008](../../docs/ADR-0008-Yerel-GitOps-Terraform-ArgoCD-Vault.md)). Varsayilan degerlerle
render 2.0.1 ile aynidir (yalniz `helm.sh/chart` etiketi ve ondan turetilen checksum'lar degisir).

### Eklenenler
- `migration.mode` (`helm` varsayilan | `argocd`). `argocd`: Argo CD chart'i `helm template` ile isler ve `.Release.Revision` hep 1'dir; Job sabit adli (`<migration.name>`) bir Argo CD Sync hook'u olur (`argocd.argoproj.io/hook: Sync`, `argocd.argoproj.io/hook-delete-policy: BeforeHookCreation`) ve her senkronda yeniden olusturulur. Gecersiz deger render'i durdurur.
- `secrets.existingSecret` (`""`). Doluysa `teknoloji-secret` olusturulmaz, `secrets.*` `required` kontrolleri atlanir, tum `secretKeyRef`'ler (PostgreSQL dahil) bu Secret'i kullanir ve pod'lara `checksum/secret` yazilmaz (yeniden baslatmayi Secret'in sahibi yapar). Secret anahtarlari: `SECRET_KEY`, `DB_USER`, `DB_PASSWORD`, `GEMINI_API_KEY`.
- `ci/argocd-values.yaml` (CI'da Argo CD + VSO render'i).

## [2.0.1] - 2026-10-03 — appVersion 2026.10.1

Duzeltme; render edilen manifestler degismez (yalniz `helm.sh/chart` etiketi ve ondan turetilen checksum'lar).

### Duzeltilenler
- `templates/NOTES.txt` git'e girdi: `.gitignore`'daki `*.txt` kurali dosyayi disliyordu, chart NOTES'suz yayinlaniyordu.
- `NOTES.txt` 2.0.0'da kaldirilan `global.namespace` yerine `.Release.Namespace` kullanir; `kubectl ... -n` ipuclari bos namespace ile cikiyordu.

## [2.0.0] - 2026-10-01 — appVersion 2026.10.1

Ilk gercek kurulum: yerel docker-desktop dogrulamasi
([ADR-0007](../../docs/ADR-0007-PostgreSQL-Gecisi-ve-Helm-Dogrulamasi.md)). Geriye uyumsuz.

### Yukseltme notu (1.0.0 -> 2.0.0)
- `secrets.postgresPassword` kalkti. PostgreSQL ve uygulama tek `secrets.dbPassword`'u kullanir; artik zorunlu.
- `global.namespace` ve `templates/namespace.yaml` kalkti: `-n <namespace> --create-namespace` kullanin.
- `config.django.allowedHosts` kalkti: `ALLOWED_HOSTS` sablonda kurulur; ek host icin `config.django.extraAllowedHosts`.
- `config.database.url` (`DATABASE_URL`) kalkti; uygulama PostgreSQL'i `DB_HOST`'tan secer.
- `backend.image.tag` / `frontend.image.tag` varsayilani `latest` -> `""` (`appVersion`).
- Migration hook'u kalkti; her revizyonda `<migration.name>-r<revizyon>` Job'u calisir.

### Eklenenler
- LibreTranslate Deployment/Service/PVC (`libretranslate.*`). Kok dosya sistemi salt okunur; yazilabilir dizinler: `.local` (PVC, modeller), `.config`, `.cache`, `/app/db` (Prometheus metrik dizini) ve `/tmp` (emptyDir).
- `config.app.*` (`REFRESH_*`, `TRANSLATE_MIN_RATIO`, `RETRANSLATE_*`, `RETENTION_DAYS`, `GEMINI_*`, `LIBRETRANSLATE_*`), `secrets.geminiApiKey`, `config.django.extraCsrfTrustedOrigins`.
- `fsGroup` + `fsGroupChangePolicy`, `migrasyon-bekle` initContainer, configmap/secret checksum annotation'lari, bilesen bazinda `containerSecurityContext`.
- Ucuncu taraf imajlar surum + digest ile sabit (`image.digest`); `ci/yerel-values.yaml`.

### Degisenler
- Backend probe'lari `/api/v1/health/` (`Host: localhost`).
- Statik dosyalar imajda (`collectstatic` build'de); pod'larda `RUN_STARTUP_TASKS=false`.
- PostgreSQL probe'lari `pg_isready -h 127.0.0.1 -d <db>`.

### Duzeltilenler
- Redis `--appendonly yes` argumani tirnaksizdi; YAML'da boolean'a donusuyor ve Kubernetes Deployment'i reddediyordu.

## [1.0.0] - 2026-03-03

Ilk chart. Hic deploy edilmedi (ADR-0007; spec 2.5'teki bulgular).
