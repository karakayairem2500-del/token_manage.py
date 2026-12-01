# CryptoSec Engine — Kripto Varlık, Blokzincir ve Ağ Güvenliği Platformu

Python, FastAPI, SQLite ve NetworkX kullanılarak geliştirilmiş; kimlik doğrulama, token/RWA/NFT yönetimi, akıllı sözleşme statik zafiyet taraması, gerçek zamanlı VPN/Geofencing risk puanlama ve Proof-of-Work (PoW) blokzincir simülasyonunu tek çatıda birleştiren tam kapsamlı arka yüz (backend) ve kontrol paneli uygulaması.

## Temel Modüller ve Mimari
- **Kimlik Doğrulama & Oturum Güvenliği:** PBKDF2-HMAC-SHA256 parola özetleme, salt üretimi, zamanlama saldırılarına karşı `hmac.compare_digest` ve `HttpOnly` çerez tabanlı oturum yönetimi
- **Ağ Analizi & Geofencing Risk Motoru:** `NetworkX` yönlü çizge (DiGraph) analizi ile cüzdanlar arası transfer yoğunluğu takibi, VPN/Proxy alt ağ tespiti ve coğrafi sınır (Geofence) ihlal skorlaması
- **Akıllı Sözleşme Statik Güvenlik Denetimi:** Sözleşme kodlarında `tx.origin`, `call.value` (Reentrancy) ve `selfdestruct` gibi kritik zafiyetlerin otomatik taranması
- **Asenkron Blokzincir & PoW Motoru:** `asyncio` tabanlı arka plan simülasyonu ile SHA-256 Proof-of-Work blok madenciliği ve zincir bütünlüğü doğrulaması
- **Token, RWA ve NFT Altyapısı:** Varlık tokenizasyonu, dinamik fiyat simülasyonu ve dijital eser (NFT) mint etme uç noktaları

## Kullanılan Teknolojiler
- **Backend:** Python 3, FastAPI, Uvicorn, Pydantic
- **Veritabanı & Çizge:** SQLite3, NetworkX
- **Frontend:** HTML5, CSS3, JavaScript, Vis-Network (Canlı Etkileşimli Ağ Grafiği)

## Kurulum ve Çalıştırma
```bash
git clone [https://github.com/karakayairem2500-del/kripto-guvenlik-ve-blokzincir-motoru.git](https://github.com/karakayairem2500-del/kripto-guvenlik-ve-blokzincir-motoru.git)
cd kripto-guvenlik-ve-blokzincir-motoru
pip install -r requirements.txt
python main.py
