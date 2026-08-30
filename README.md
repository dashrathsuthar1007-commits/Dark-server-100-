# Ghost Chat

100% incognito, peer-to-peer text chat. Koi database nahi, koi log file nahi
— sab kuch RAM me hai aur room khali hote hi turant delete ho jaata hai.
Chat messages seedhe browser-to-browser (WebRTC) jaate hain; ye server sirf
connection setup (signaling) relay karta hai.

## Chalane ka tarika

```bash
npm install
npm start
```

Fir browser me kholo: `http://localhost:8080`

## Kaise use karein

1. Ek "Private User ID" apne aap ban jaati hai (sirf memory me, kahin save nahi)
2. Do options milte hain:
   - **Deploy My Server** — host bano, ek secret connection code milega
   - **Connect Friend** — server address + code daal ke judo
3. Ek room me unlimited log connect ho sakte hain (full-mesh WebRTC)
4. Text messages aur links dono bhej sakte ho
5. "🔥 Sab kuch clear karo" button dabate hi sab kuch turant memory se gayab

## Deploy

Kisi bhi Node.js-supporting host (Railway, Render, apna VPS, Termux, etc.)
par chala sakte ho. Bas `PORT` environment variable set kar sakte ho agar
default 8080 nahi chahiye.

## Privacy design

- Koi database, koi log file nahi
- Server sirf WebRTC offer/answer/ICE candidates relay karta hai — chat
  content usko dikhta hi nahi
- Room signaling server ki RAM me sirf tab tak rehta hai jab tak koi
  connected hai
- Client side localStorage/sessionStorage/cookies ka use hi nahi hota
