INSPACIOUS · A Design Studio — Website / Web App
Design & Development by zvyii.com
=================================================

FILES
  index.html          The full website (all pages, cart, 3D, animations)
  favicon.ico / favicon.svg / icons/   Browser tab icon, phone home-screen icons
  site.webmanifest    Makes the site installable as an app (Android / Chrome / Edge)
  sw.js               Offline support after first visit (works only on https)
  og-image.jpg        Preview image shown when the link is shared on WhatsApp / Facebook
  js/three.min.js     3D engine for the hero room (bundled so it loads fast)
  robots.txt          Lets Google index the site

HOW TO PUT IT LIVE
  Upload ALL files and folders, exactly as they are, to your hosting
  (Hostinger / GoDaddy public_html, Netlify, Vercel, GitHub Pages...).
  The site must open on https:// for the app install + offline features.

AFTER GOING LIVE (2 minutes)
  In index.html, search for  og:image  and  twitter:image  and change
  og-image.jpg  to the full link, e.g.  https://yourdomain.com/og-image.jpg
  Also fill  og:url  with  https://yourdomain.com/

EDITING CONTENT (inside index.html)
  Phone / WhatsApp : search 919784074785
  Prices           : in the list "const P = [" change  price:null  to e.g.  price:45000
  Photos           : in "const IMG = {" replace a photo id with a full link to your own photo
  Social links     : search  aria-label="Facebook"  (and Instagram, LinkedIn) and replace  href="#"
