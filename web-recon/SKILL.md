---
name: web-recon
description: >
  Apollo.io filtrelenmiş şirket listesini tarayıp her şirket için website +
  LinkedIn + çalışan sayısı + yetkili kişileri Apollo'dan çeker, sonra şirketin
  websitesine girip telefon + e-posta toplar ve AI ürün/iş yapıp yapmadığını
  tespit eder. Sonucu Excel sütun düzenine birebir uyan .xlsx (ve yedek CSV)
  tablosuna yazar. Playwright MCP kullanır: browser_navigate, browser_evaluate,
  browser_snapshot, browser_wait_for, browser_tabs. Tetikleyiciler:
  "şirket tara", "apollo listesini işle", "iletişim bilgisi topla",
  "AI iş yapıyor mu", "şirket websitelerini kontrol et", /web-recon.
---

# web-recon — Apollo Keşif & Veri Toplama Skill'i

## Amaç

Apollo.io filtrelenmiş arama (veya şirket listesi) → her şirket için website +
LinkedIn + çalışan sayısı + yetkili kişiler (Apollo'dan) + telefon + e-posta +
AI durumu (şirket websitesinden) → Excel'e hazır **.xlsx** tablo.

> **Ana ders (batch1, 2026-06-15):** Apollo org sayfası website/LinkedIn/çalışan/
> lead'i %100 verir → en güvenilir kaynak. Google aramaya gerek yok. Telefon/email
> Apollo'da kilitli (kredi) → şirket websitesinden alınır.

## Gerekli Araçlar (Playwright MCP — ToolSearch ile yükle)

| Araç | Ne için |
|------|---------|
| `browser_navigate` | Apollo org / şirket websitesi aç |
| `browser_evaluate` | Sayfadan JS ile veri çek (asıl iş aracı — snapshot'tan hızlı/temiz) |
| `browser_wait_for` | Apollo lead'leri async yüklenir; "Suggested leads" çıkana kadar bekle |
| `browser_tabs` | Apollo companies sekmesi ↔ org sekmesi geçiş |
| `browser_snapshot` | Gerekirse element ref'i; genelde evaluate yeter |
| `browser_press_key` | Apollo "Quick search" dialog fokus çalarsa `Escape` |

> **Kural:** Veri çekimi `browser_evaluate` ile. Apollo snapshot'ı ~67KB gürültü
> (Quick search dialog fokus çalar) → evaluate ile DOM'dan direkt oku.

## Ön koşul — Apollo login

Apollo giriş ister. Playwright tarayıcısı ayrı oturum.
1. Org linkine git → `/login`'e düşerse kullanıcıdan **manuel giriş** iste
   (açık pencerede Google/email ile). "tamam" deyince devam.
2. **Email/telefon reveal Apollo kredisi harcar** → varsayılan: kullanma, websiteden
   al. Kullanıcı "Apollo kredisi kullan" derse "Access email" butonuna bas.

## Girdi

- **Apollo filtrelenmiş search URL'i** (`app.apollo.io/#/companies?...`) — tercih edilen.
- Veya org linkleri listesi / şirket isimleri.
- Liste yoksa kullanıcıdan iste.

## Çıktı — Excel sütun düzenine BİREBİR

Birincil: **`<outputs>/YYYY-MM-DD_web-recon.xlsx`** (sütunlar ayrık, Excel'de direkt açılır).
Yedek: aynı isimde `.csv` (UTF-8 BOM).

Sütun sırası:
```
Marka Ismi,Kisi Ismi,Kisi Ismi 2,Telefon no,Telefon no 2,E-Mail,E-Mail 2,WebSitesi,AI Prodducts yes/no,Calisan Sayisi,LinkedIn
```

| Sütun | Kaynak | Kural |
|-------|--------|-------|
| Marka Ismi | Apollo | şirket adı |
| Kisi Ismi | Apollo leads | en kıdemli kişi (CEO/Founder/Managing Director/GM) |
| Kisi Ismi 2 | Apollo leads | ikinci kıdemli, yoksa boş |
| Telefon no | website İletişim | birincil; `tel:` linki en güvenilir |
| Telefon no 2 | website İletişim | varsa ikinci, yoksa boş |
| E-Mail | website İletişim | birincil; `mailto:` en güvenilir |
| E-Mail 2 | website İletişim | varsa ikinci, yoksa boş |
| WebSitesi | Apollo | resmi domain |
| AI Prodducts yes/no | website içerik | `yes`/`no` — İSME değil İÇERİĞE bak |
| Calisan Sayisi | Apollo | sayı (LinkedIn'e gerek yok) |
| LinkedIn | Apollo | şirket LinkedIn URL'i |

> Bulunamayan hücre **boş** — asla uydurma.

## Akış (her şirket için tekrarla)

### 0. Şirket listesini al
Apollo companies sekmesinde `browser_evaluate` ile org linklerini + toplam sayıyı çek:
```js
() => {
  const t=document.body.innerText;
  const total=(t.match(/of\s+([\d,]+)\b/)||[])[0];
  const seen=new Set(), companies=[];
  for(const a of document.querySelectorAll('a[href*="/organizations/"]')){
    const href=a.href.split('?')[0], name=a.innerText.trim();
    if(name && !seen.has(href)){seen.add(href); companies.push({name,href});}
  }
  return {total, companies};
}
```
> Liste >25 ise sayfalama (`page=2...`) gerekir; her sayfayı sırayla çek.

### 1. Apollo org sayfası → website + LinkedIn + çalışan + lead
1. `browser_navigate` org linkine.
2. `browser_wait_for` text `"Suggested leads"` (async; ~8sn).
3. `browser_evaluate`:
```js
() => {
  const out={};
  out.name=document.title.replace(' - Apollo','').trim();
  const ext=[...document.querySelectorAll('a[href]')].map(a=>a.href)
    .filter(h=>/^https?:/.test(h)&&!/apollo\.io/.test(h));
  out.externalLinks=[...new Set(ext)]; // website + linkedin (+ facebook vb)
  const t=document.body.innerText;
  out.employees=(t.match(/([\d,]+)\s+employees/i)||[])[1]||null;
  const i=t.indexOf('Suggested leads');
  out.leadsSeg=i>=0?t.slice(i,i+700):null; // isim + ünvan + departman
  return out;
}
```
4. `externalLinks`'ten website (linkedin/facebook olmayan) + LinkedIn URL ayır.
5. `leadsSeg`'ten en kıdemli 2 kişi → Kisi Ismi, Kisi Ismi 2 (ünvana göre: C-Suite/
   Founder/Director/Manager öncelikli).

### 2. Şirket websitesi → telefon + email + AI
1. `browser_navigate` website. (Cloudflare "Bir dakika lütfen" çıkarsa 5-6sn bekle/reload.)
2. `browser_evaluate`:
```js
() => {
  const A=[...document.querySelectorAll('a[href]')];
  const mailto=[...new Set(A.filter(a=>a.href.startsWith('mailto:')).map(a=>a.href.slice(7).split('?')[0].trim()))];
  const tel=[...new Set(A.filter(a=>a.href.startsWith('tel:')).map(a=>a.href.slice(4)))];
  const contact=[...new Set(A.filter(a=>/contact|iletisim|iletişim/i.test(a.href+a.innerText)).map(a=>a.href))].slice(0,4);
  const t=document.body.innerText;
  const emails=[...new Set((t.match(/[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}/g)||[]))];
  const phones=[...new Set((t.match(/(\+?\d[\d\s().\-\/]{8,}\d)/g)||[]))].slice(0,6);
  const kw=['yapay zeka','artificial intelligence','machine learning','makine öğren','deep learning','derin öğren',' LLM','GPT','neural','sinir ağ','chatbot','computer vision','görüntü işleme','data science','veri bilimi','generative','üretken'];
  const aiHits=kw.filter(k=>new RegExp(k,'i').test(t));
  return {mailto,tel,contact,emails,phones,aiHits};
}
```
3. Anasayfada telefon/email yoksa `contact` linkine git, tekrar çalıştır.
4. `mailto`/`tel` öncelikli (en temiz). Yoksa metin regex'i. Doldur.
5. **AI etiketi:** `aiHits` boşsa `no`. Doluysa **bağlam** kontrol et — gerçek AI ürün/
   hizmet mi yoksa ad/tesadüf mü? Şüpheliyse `no` + sohbette belirt.
   > Tuzak: "AI Turkey" = Animation International (firma adı), yapay zeka değil.
   > Bir çalışanın "AI Content Creator" ünvanı = firma AI ürünü demek değil.

### 3. Satırı biriktir
Veriyi 11 alanlık satır olarak diziye ekle.

## Bitişte — .xlsx üret (Excel COM, PowerShell)

CSV'yi Türkçe Excel `;` beklediği için tek sütuna yığıyor → **gerçek .xlsx yaz**:
```powershell
$excel = New-Object -ComObject Excel.Application
$excel.Visible=$false; $excel.DisplayAlerts=$false
$wb=$excel.Workbooks.Add(); $ws=$wb.Worksheets.Item(1); $ws.Name="Sirketler"
# $data = başlık + satırlar (object[,]); $rows,$cols
$range=$ws.Range($ws.Cells.Item(1,1),$ws.Cells.Item($rows,$cols))
$range.NumberFormat="@"          # metin -> telefon baştaki 0/+ korunur
$range.Value2=$arr
$ws.Rows.Item(1).Font.Bold=$true
[void]$ws.Columns.AutoFit()
$wb.SaveAs($xlsx,51); $wb.Close($false); $excel.Quit()  # 51=xlsx
```
Yedek: aynı veriden UTF-8 BOM `.csv` de yaz (Google Sheets/yedek için).

## Bitişte — rapor
- Özet: kaç şirket, kaç website, kaç `yes` AI, hangi hücreler eksik.
- KPI ölç: dolu hücre oranı, website isabeti, AI etiketi (spot-check).
- Dosya yolları (.xlsx + .csv).
- Engellenen şirket (Cloudflare/login) varsa ayrı listele.

## Sınırlar / Dikkat
- Apollo email/telefon reveal kredi harcar → varsayılan kullanma.
- Email/telefon/isim asla uydurma; yoksa boş.
- Cloudflare/captcha/login duvarını zorlama → website var işaretle, eksik bırak, devam.
- İsme bakarak AI etiketleme — içeriğe bak.
- Her şirket arası gereksiz screenshot/snapshot alma → bağlam şişer, evaluate kullan.

## Hızlı başlatma
"web-recon ile şu Apollo listesini tara" → Apollo login doğrula → org listesini çek →
şirket şirket işle → .xlsx + .csv üret → KPI raporla.
