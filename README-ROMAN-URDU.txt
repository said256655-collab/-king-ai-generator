KING AI GENERATOR — SETUP GUIDE (Roman Urdu)

IS ZIP MEIN KYA HAI?
- index.html: White responsive website (mobile + computer)
- api/generate.js: AI provider ko video request bhejta hai
- api/status.js: Video generation ka status aur output check karta hai
- package.json / vercel.json: Deployment settings

ZAROORI HAQEEQAT:
Ye project real AI generation ke liye backend tayyar karta hai, lekin AI provider ka API token aur compatible video model configure kiye baghair videos generate nahi hongi. 20–30 videos rozana, 1080p aur 8–15 sec ki support provider ke plan, model ki capabilities aur credits par depend karti hai. 10-second generation ki guarantee nahi. Free unlimited generation ka wada mumkin nahi.

DEPLOY KARNE KA TAREEQA (Vercel + GitHub):
1. ZIP ko extract/unzip karein.
2. GitHub par account bana kar New repository banayein.
3. Is folder ki tamam files repository mein upload karein (Add file > Upload files > Commit changes).
4. Vercel par sign in karein aur Add New > Project select karein.
5. Apni GitHub repository Import karein aur Deploy dabayein.
6. Vercel Project > Settings > Environment Variables mein:
   Name: REPLICATE_API_TOKEN
   Value: apna private API token
   Is token ko kabhi HTML, GitHub ya kisi public jagah par paste na karein.
7. Optional variable:
   Name: REPLICATE_MODEL
   Value: provider par model ka owner/name, misaal: prunaai/p-video
8. Save karke Deployments tab se Redeploy karein.
9. Vercel jo website URL de, use Chrome mein kholein. Android par Chrome menu (3 dots) > Add to Home screen se shortcut bana sakte hain.

MODEL CONFIGURATION BOHAT ZAROORI:
api/generate.js mein input object filhal prompt, aspect_ratio, duration aur resolution bhejta hai. Har AI model ke input fields mukhtalif hote hain. Replicate par apne chune hue model ki API documentation dekh kar fields aur allowed values match karein. Agar model duration 8/10/15 ya 1080p support nahi karta to us option ko select karne se error aa sakta hai. Kuch models video output MP4 URL ke bajaye doosre format mein dete hain.

SECURITY:
API token sirf Vercel Environment Variables mein rakhein. Token ko browser code ya GitHub repo mein kabhi na daalein. API usage aur billing ki zimmedari account owner ki hoti hai; payment/billing setup ke liye parent/guardian ki madad lein.

DAILY 20–30 VIDEOS:
Is starter project mein daily quota/accounting system shamil nahi. Public website par users ke liye daily limits lagani hon to secure database + login + server-side rate limiting add karna hoga. Sirf browser ke andar counter rakhna secure nahi hota.

TROUBLESHOOTING:
- "AI provider is not connected": Vercel token set nahi hua ya redeploy nahi kiya.
- Model input error: api/generate.js ka input schema model docs ke mutabiq update karein.
- Generation slow: ye provider/model load aur video length par depend karta hai.
- Download fail: model ka output URL browser-download/CORS rules ke tehat accessible hona chahiye.
