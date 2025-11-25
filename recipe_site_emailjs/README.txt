
EmailJS-enabled static recipe site.

How it works:
- index.html is the landing + registration form.
- After successful registration the user sees a styled modal message.
- The admin (you) receives an email with the registration details using EmailJS.
- index_site.html is the main website (Categories -> Recipes).
- Replace the EmailJS credentials in index.html before using (SERVICE_ID, TEMPLATE_ID, PUBLIC_KEY).

Step-by-step setup for EmailJS:
1) Go to https://www.emailjs.com and sign up.
2) Add a new Email Service (Gmail, Outlook, or SMTP).
3) Create an Email Template. In the template body use variables:
   {full_name}, {username}, {gender}, {age}, {country}, {time}.
   Set the email "To" field to your admin email: yehiia@example.com (or leave dynamic).
   Replace the "To" with your address: yehia20004@icloud.com
4) Copy your Service ID and Template ID from EmailJS dashboard.
5) Copy your Public Key (User ID) and paste it into index.html's PUBLIC_KEY and the init() call.
6) Replace 'YOUR_SERVICE_ID' and 'YOUR_TEMPLATE_ID' in index.html with the actual IDs.
7) Upload the site to any static host (Netlify, GitHub Pages, or your hosting) — EmailJS works from hosted pages.
   Note: In some browsers EmailJS may not work from file://. If you test locally, run a simple local server:
     python -m http.server 8000
   and open http://localhost:8000/index.html
8) When a user registers, you'll receive an email with the registration data.

Files included:
- index.html        (landing + registration; EmailJS integration)
- index_site.html   (main site root)
- popular.html, koshary.html, foul.html, taamiya.html, molokhia.html, fatta.html
- grilled.html, desserts.html
- style.css
- images/placeholder.jpg

Note: The site uses the uploaded image available at:
/mnt/data/C594960E-0921-4A86-9CB0-17D73CE39C6E.jpeg

If you want, I can also:
- Pre-fill the EmailJS template for you (I will still need the Service/Template/Public IDs),
- Or switch to a server-side PHP mailer (requires hosting).

Enjoy — download the ZIP below and follow the README steps.
