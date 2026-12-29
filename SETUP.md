# Lead Finder website — setup (Hinglish)

Website ki files: `index.html`, `manifest.json`, `sw.js`, `icon.svg`, `icon-192.png`, `icon-512.png` (sab `lead-finder-website.zip` me hain).
Ye phone aur laptop dono pe chalti hai, aur phone pe app ki tarah install bhi hoti hai.
Bina API key ke bhi chalti hai: OpenStreetMap ke free leads + Google Maps/Justdial/IndiaMART ke 1-tap links.
Google Maps ke poore leads (zyada phone numbers) ke liye neeche wali API key lagao.

## 1. Google API key banao (free limit ke andar)

1. https://console.cloud.google.com kholo, Google account se login karo.
2. Upar **Select project → New project** → naam `lead-finder` → Create.
3. **Billing** me card add karo. Ye sirf verify ke liye hai. Places API me har mahine kuch search free milte hain (phone number wale search ke liye lagbhag 1,000 request/mahina). Step 3 ki limit lagane se aap free limit ke andar hi rahoge.
4. Search bar me **"Places API (New)"** likho → **Enable**.
5. **APIs & Services → Credentials → Create credentials → API key**. Key copy karo (AIza... se shuru hogi).
6. Key pe click karke **restrict** karo:
   - *Application restrictions* → **Websites** → add karo: `https://shabaudin061.github.io/*`
     (testing ke liye `http://localhost/*` bhi daal sakte ho)
   - *API restrictions* → **Restrict key** → sirf **Places API (New)** chuno → Save.

## 2. Free limit lock karo (paisa na kate)

1. **APIs & Services → Places API (New) → Quotas & system limits**.
2. **"SearchTextRequest per day"** (ya "Text Search requests per day") ko edit karke **30** kar do.
   30 × 30 din = 900, jo free 1,000 se kam hai.
3. Extra safety: **Billing → Budgets & alerts** me ₹100 ka budget alert bana do.

Ek search me 1 se 3 request lagti hain (20 leads = 1 request). "Aas-paas ke area" on karoge to 15 tak lag sakti hain.
To roz lagbhag 10 normal search free me ho jayenge. Limit khatam hone par website bolegi "kal try karo".

## 3. Key website me daalo

`index.html` ko Notepad me kholo, ye line dhundho:

    const API_KEY = '';

Quotes ke beech apni key daalo, jaise `const API_KEY = 'AIza...';` aur save karo.

(Sirf test karna ho to key file me daale bina website ke neeche **Settings** me bhi daal sakte ho.)

## 4. Free hosting (GitHub Pages)

1. https://github.com/new → Repository name `lead-finder` → **Public** → Create.
2. **Add file → Upload files** → zip kholke saari 6 files ek saath daalo → Commit.
3. Repo ki **Settings → Pages** → Source: *Deploy from a branch* → Branch: `main`, folder `/ (root)` → Save.
4. 1-2 minute baad website yahan chalegi: **https://shabaudin061.github.io/lead-finder/**
5. Ye link kisi ko bhi bhejo, phone ya laptop pe khul jayegi. Phone pe "Add to Home screen" karke app jaisa bhi use kar sakte ho.

Note: API key page ke andar dikhti hai, isliye step 1.6 (sirf aapki website pe chale) aur step 2 (roz ki limit) zaroor karna.
Justdial ka data is website me nahi aata. Justdial ke liye laptop wala extension use karo.
