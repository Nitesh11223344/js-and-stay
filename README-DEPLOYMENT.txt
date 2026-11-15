JAWAI SAFARI AND STAY — MULTIPAGE FUNCTIONAL RELEASE

Upload every file in this ZIP, including the assets folder, into the same web-root directory.

REAL INDIVIDUAL URLS:
index.html (home)
safaris.html (safari listing and six packages)
stays.html (stay listing and four packages)
experience.html (expert safari)
itinerary.html (itinerary tabs)
faq.html (questions + booking/cancellation policies)
trip-calculator.html (standalone calculator)
safari-booking.html (date/guests/package/vehicle/add-on enquiry)
resort-booking.html (stay/check-in/out/rooms/package enquiry)
enquiry.html (general enquiry)
quick-enquiry.html (room + safari + dates quick enquiry)
contact.html (WhatsApp, Email, Instagram contact choices)
cart.html (add/remove/clear/checkout)
booking-confirmation.html (request prepared -> WhatsApp handoff)

ALL 6 safari package BOOK NOW buttons have separate deep links like:
/safari-booking.html?experience=Morning+Leopard+Safari
ALL 4 stay REQUEST AVAILABILITY buttons have separate deep links like:
/resort-booking.html?stay=Ultra+Luxury+Jawai
ALL add-to-cart buttons have unique deep links like:
/cart.html?add=safari-morning and /cart.html?add=stay-ultra

Important notes:
- No instant room confirmation, real-time inventory, payment processor or server-side order record is present. These are WhatsApp enquiry requests only.
- Form submit stores the message in browser sessionStorage and navigates to a review/thank-you page. Visitor must click Continue to WhatsApp AND press Send. Do not count a prepared message as a delivered lead.
- The cart persists only in a visitor's current browser using localStorage.
- WhatsApp phone currently configured as 917728925865, email jawaisafariandstay@gmail.com. Confirm these with owner.
- Meta Pixel ID 1672612127546372 appears on every HTML page; PageView is separate per URL. WhatsApp Contact fires upon click. Confirm ID and consent/privacy before campaigns.
- Meta ad billing does not depend simply on single page vs multi-page. Test with Meta Pixel Helper / Events Manager on live site.
- The original large homepage scripts/hidden sections are retained on section URLs for compatibility with existing interactive features. The visible landing section is page-specific and all CTAs now use independent URLs.
- This package has local static link/asset and JavaScript syntax checks. Live WhatsApp delivery, Meta tracking, and real-device browser testing must be verified after deployment.
