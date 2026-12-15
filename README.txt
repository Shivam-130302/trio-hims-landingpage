TRIO HIMS - LANDING PAGE, PHOTO VERSION
=======================================

What it is
  One page for ads. Everything is in index.html; pictures, logos and fonts are in assets/.
  Open index.html in a browser, or upload the whole folder to any host. No build step.

Where the form sends enquiries
  Near the end of index.html, in the line that starts with  var SITE = {
    leadEndpoint  empty now: the visitor's details open as a ready message in WhatsApp.
                  Put your server address here and the form posts the details there instead.
    whatsapp      the WhatsApp number, with 91 in front.
    phoneText     the number shown if sending fails.
  The sales email (salestriohims@landmarksol.com) is in three places: questions, last screen, footer.
  The form sends: name, phone, email (optional), hospital, city, modules, and the ad tags
  (utm_source, utm_campaign, gclid).

Before going live
  - Share picture: og:image must be the full web address, for example
    https://your-domain/assets/share-image.jpg  (WhatsApp and Facebook do not read a short path).
  - Add your Google Ads / Meta tracking codes.

Photos (Pexels licence: free for business use, credit not required)
  assets/lady-doctor.webp  Antoni Shkraba       https://www.pexels.com/photo/6749777/
  assets/team.webp         RDNE Stock project   https://www.pexels.com/photo/6129142/
  The people are models. Do not show them as your customers or staff.

Icons: Lucide (ISC licence). Fonts: Anek (SIL Open Font License).
Chrome, Android, Apple, Excel and PDF logos belong to their owners; they only show what the software works with.
