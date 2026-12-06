# Kharcha Diary

Roz ka kharcha aur aamdani likhne ka simple tracker. Koi install ya build nahi chahiye.

## Kya karta hai

- Upar is mahine ka total kharcha, Mobile aur Cash ka alag hisaab
- Kharcha aur aamdani (salary, room rent, aur bhi) date ke hisaab se likhna
- "Hisaab dekho" button: popup me mahine ka kitna aaya, kitna gaya aur kitna bacha
- Pichle mahine dekhne ke liye ‹ › button

## Files

- `index.html`: poora app
- `manifest.webmanifest`: Home Screen par app ki tarah kholne ki settings
- `icons/`: app icon (`icon.svg` original hai, baaki PNG sizes hain)

## Data kahan save hota hai

Data browser ki `localStorage` me save hota hai. Matlab:

- Data sirf usi phone ya computer par rahega
- Browser ka data saaf karne par data mit jayega
- iPhone par Home Screen wale app ka data Safari ke data se alag hota hai

## GitHub Pages par chalana

1. Repository me saari files aur `icons` folder upload karo (folder ka structure waisa hi rakho).
2. Settings, phir Pages me "Deploy from a branch" chuno, branch `main` aur `/ (root)` rakho.
3. `https://<aapka-username>.github.io/<repository-naam>/` par app khulega.

## iPhone par Home Screen app banana

1. Link ko Safari me kholo.
2. Share button, phir "Add to Home Screen" dabao.
3. "Open as Web App" chalu rakho aur Add dabao.

Agar pehle se purana icon bana hua hai to use hata ke dobara add karo.
