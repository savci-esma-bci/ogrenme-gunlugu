# Berger Etkisi

## Nerede karşılaştım? 
"UCI Machine Learning EEG Eye State" veri seti ile çalışırken ve 
EEG sinyallerinden kişinin gözünün açık olup olmadığını kestirmeye çalışan 
makine ve derin öğrenme modelleri geliştirirken karşılaştım.

## Ne öğrendim? 
Berger etkisi, kişinin gözlerini kapattığında oksipital bölgedeki alfa bandı
sinyal gücünün belirgin şekilde artması ve gözler açıldığında hızla düşmesidir.
İlk kez 1929'da Hans Berger tarafından gözlemlenmiş ve EEG kayıtlarının kalite testi
için bir kontrol olarak kullanılmaktadır.

## Örnek 
Aşağıdaki Pytho kodu "scipy.signal.welch" ile göz kapalı/açık EEG verilerinin
alfa bandındaki ortalama güç spektral yoğunluğunu (PSD) karşılaştırır.
Not: Çalışmada kullanılan kod bloğu değildir, sadece örnek için yazılmıştır.

```python
import numpy as np
from scipy.signal import welch

fs = 256  # sampling frekansi (hz)

# psd hesapla
f_kapali, p_kapali = welch(eeg_goz_kapali, fs=fs, nperseg=512)
f_acik, p_acik = welch(eeg_goz_acik, fs=fs, nperseg=512)

# alfa bandi (8-12hz)
alfa = (f_kapali >= 8) & (f_kapali <= 12)

# alfa psd hesapla
guc_kapali = np.trapezoid(p_kapali[alfa], f_kapali[alfa])
guc_acik = np.trapezoid(p_acik[alfa], f_acik[alfa])

print(f"Göz kapalı: {guc_kapali:.4f}")
print(f"Göz açık: {guc_acik:.4f}")
``` 

## Kaynak
- [H. Berger (1929) - Über das Elektrenkephalogramm des Menschen](https://doi.org/10.1007/BF01797193)
- [SciPy Dokümantasyonu - scipy.signal.welch](https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.welch.html)
