# Website हल्की करने का अलग-file system — Plan

तारीख़: 28 December 2026
स्थिति: Local build तैयार, **upload अभी नहीं किया है**

## क्या बदला

- पहले: एक ही `index.html` = 18,529,187 bytes (18.53 MB), सारे design की photo और आवाज़ उसी file के अंदर embedded थीं।
- अब: `index.html` = 423,733 bytes (करीब 0.42 MB)। 94 embedded photo/audio निकालकर 91 अलग files में रखे हैं (3 duplicate photo एक ही file से चलती हैं)।
- Code, CSS, animation, text बिल्कुल वैसा ही है — जाँच में path के अलावा पूरी file identical मिली। Photo की quality भी वैसी ही है, कोई photo छोटी या compress नहीं की गई, सिर्फ़ file से बाहर निकाली गई है।

## Files कहाँ हैं

- `index.html` — homepage, सारे design का code, admin data binding
- `assets/home/` — 6 files, 196 KB (homepage के card photo)
- `assets/lotus/` — 14 files, 377 KB
- `assets/gate/` — 20 files, 503 KB
- `assets/ghar/` — 11 files, 6.55 MB (गाना song.mp3 2.37 MB समेत)
- `assets/ghat/` — 7 files, 1.68 MB
- `assets/nakshatra/` — 12 files, 2.05 MB (शंख आवाज़ समेत)
- `assets/nagada/` — 21 files, 2.14 MB
- कुल: 91 asset files + index.html = 92 files, कुल size करीब 13.9 MB (पहले 18.53 MB, base64 का अतिरिक्त भार हट गया)
- Royal Maroon Gold और Royal Palace Book में भारी embedded photo थी ही नहीं, उनका code index.html में ही है।
- `admin.html` और `nr-invitations-share-preview.jpg` repo में पहले से हैं, वैसी ही रहेंगी, दोबारा upload नहीं करनीं।

## Load कैसे होगा

- Homepage खोलने पर: index.html (0.42 MB) + home photo (0.20 MB) = करीब 0.62 MB। बाकी design की photo load नहीं होगी।
- View Demo दबाने पर: सिर्फ़ उसी design की photo आएगी, जैसे Nagada demo पर सिर्फ़ `assets/nagada/` की files।
- ग्राहक का card (`?slug=...`) खुलने पर: सिर्फ़ उसके design की photo आएगी।
- Homepage, admin panel और ग्राहक link बिल्कुल वैसे ही रहेंगे, कोई link नहीं बदलेगा।
- आगे नया design बने तो उसकी photo `assets/<नया-design>/` में जाएगी, index.html में सिर्फ़ उसका code जुड़ेगा (करीब 30–50 KB)। 50–100 design पर भी homepage भारी नहीं होगा। बहुत design हो जाने पर design code भी अलग file में ले जाना दूसरा चरण होगा।

## Upload के समय ध्यान

1. `index.html` और पूरा `assets/` folder एक साथ repo में डालना है, folder का ढाँचा `assets/<design>/<photo>` वैसा ही रहना चाहिए। सिर्फ़ index.html डालने से photo नहीं आएँगी।
2. Upload के बाद live जाँच: homepage 8 design, `?demo=nagada`, एक पुराना demo (`?demo=lotus` या `?demo=ghar`), test card `aarav-meera-nagada-test`, पुराना `raj-panwat`।
3. Backup रखा है: `workspace/projects/nr-capturez-wedding/backup/index-before-light-split-2026-12-28.html`
