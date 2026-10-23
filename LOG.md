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
- Removed the unused `public/profile.jpg` asset from the main site project.
- Removed the now-empty `public` folder from the main site project.
- Labeled testimonials as Wyzant Reviews and noted that they are selected excerpts from public Wyzant reviews.
- Reduced hero heading size and hero vertical spacing so more content appears above the fold.
- Tightened hero top spacing further and reduced the headline scale again after review.
- Moved hero content from vertical-center to top-aligned and reduced top padding again.
- Added back a modest amount of top padding so the hero feels balanced rather than cramped.
- Reworked the hero from a dark visual into a lighter academic background and reduced its overall height.
- Reduced the hero height and button spacing further, and updated the hero copy to include Algebra 1.
- Refined the hero copy to use `Algebra` and removed the trailing period.
- Reduced the hero bottom space further by lowering min-height and removing bottom padding under the CTA row.
- Added a `Credentials` section title above the three proof cards near the top of the page.
- Updated the second credentials card to a more compact Competition Math summary.
- Added Algebra to the Advanced Coursework service description.
- Renamed the third Services card from `Advanced coursework` to `Coursework`.
- Replaced the `mailto:` contact form flow with an in-page background submission to `/api/contact`.
- Added a Vercel serverless contact endpoint and environment variable template for email delivery.
- Updated the contact email subject line to `Tutoring Inquiry from <name>`.
- Added a local `.env.local` template for contact form configuration.
- Removed the Services section heading text to keep that section more compact.
- Checked responsive behavior at 320px, 390px, 768px, and 1440px widths; no horizontal overflow found.
- Tightened small-mobile spacing so the contact form has more usable width.
- Removed the phone number and email address from the Contact section and footer; visitors reach out through the contact form.
- Removed "Incoming" from the Turing Scholars credential and About list item.

## Notes

- The current contact form is static and opens the visitor's email client. A production background-submit form will need a small backend or form service.
- The booking app remains separate and unchanged.
