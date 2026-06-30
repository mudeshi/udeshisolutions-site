# Udeshi Solutions Main Site Log

## 2026-06-30

- Created `udeshisolutions-main` as a sibling project to the booking app.
- Added a static first version of the main website using `index.html` and `styles.css`.
- Reused the existing profile image from the booking app as the first hero visual.
- Added top navigation for Services, About, Approach, Contact, and a direct booking link.
- Pointed booking calls to action to `https://booking.udeshisolutions.com`.
- Reduced oversized typography for a calmer, more modern feel.
- Added a contact section with:
  - short inquiry form,
  - email submit behavior through `mailto:luv.udeshi@gmail.com`,
  - separate direct booking button.
- Replaced generic highlights with Wyzant-profile-backed differentiators:
  - PRIMES-USA research,
  - USAMO qualifier and five-time AIME qualifier,
  - UT Austin Turing Scholars.
- Revised About into a resume-style summary using the provided Wyzant profile copy.
- Updated services to focus on SAT Math, AMC/AIME, and advanced coursework.
- Added a short reviews section using concise excerpts from the provided public reviews.
- Refined review excerpts to remove lesson counts and emphasize more impactful quotes.
- Added a slow rotating testimonial panel with additional review excerpts.
- Added phone number `571.460.8064` to the Contact section.
- Removed the personal photo from the hero and replaced it with a full-width math-themed visual background.
- Labeled testimonials as Wyzant Reviews and noted that they are selected excerpts from public Wyzant reviews.
- Checked responsive behavior at 320px, 390px, 768px, and 1440px widths; no horizontal overflow found.
- Tightened small-mobile spacing so the contact form has more usable width.

## Notes

- The current contact form is static and opens the visitor's email client. A production background-submit form will need a small backend or form service.
- The booking app remains separate and unchanged.
