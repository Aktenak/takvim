# Sürüm çıkarma

**Resmi sürüm akışı artık `v*` etiketi + `.github/workflows/release.yml`
üzerinden gidiyor:** sürümü `ui/surum.py`'de yükselt (TEK kaynak:
`pyproject.toml` onu okuyor, Ayarlar kutusu onu gösteriyor; `test_surum.py`
kurulu paketle karşılaştırıyor) → **güvenlik incelemesi:** önceki etiketten bu
yana olan farkı incele (`/security-review`), sonucu `guvenlik/incelemeler/vX.Y.Z.md`
olarak yaz ve commit et (sıra ve biçim: `guvenlik/incelemeler/README.md`) → etiket at
(`git tag vX.Y.Z && git push origin vX.Y.Z`) → workflow önce güvenlik kapısını
(`scripts/guvenlik_kapisi.py`) çalıştırır: kayıt yoksa, sonuç `geçti` değilse ya da
incelemeden sonra kod değiştiyse sürüm durur → testleri çalıştırıp `.exe`'yi derler, exe'yi duman testinden geçirir (`scripts/exe_duman.py`, kural 82), SHA256 + build provenance
attestation üretir → taslak (draft) bir release açar (exe + `SHA256SUMS.txt`
ekli) → notları elle yaz → yayımla. `workflow_dispatch` ile de tetiklenebilir,
o zaman release AÇMAZ, yalnızca artifact yükler (deneme/doğrulama içindir).
AGENTS.md'deki yerel derleme komutu hâlâ geçerli ama artık YALNIZCA geliştirirken
".exe güncel mi" diye sınamak için gerekli — resmi `.exe`'yi elle derleyip
release'e elle yükleme, workflow yapıyor.

Sistem Python'unu değil **her zaman `.venv\Scripts\python.exe`** kullan.
Özellikle `.exe` derlerken: sistem Python'unda `python-dateutil` yok, PyInstaller
bunu hata vermeden atlar ve exe açılışta `No module named 'dateutil'` ile ölür
(Ekim 2026'da yaşandı). `.venv` silinmişse önce
`python -m venv .venv; .\.venv\Scripts\python.exe -m pip install -e ".[dev,build]"`,
sonra derle; `build\takvim\warn-takvim.txt` içinde "missing module named dateutil"
satırı olmamalı, ardından `scripts\exe_duman.py --exe dist\Takvim.exe` çalıştır.
