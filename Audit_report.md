Website Performance and Accessibility Audit Report

Site audited: Krishnanjali – Personal Portfolio Website
Website URL: https://krishnanjalikallapari152007-png.github.io/Portfolio/
GitHub Repository: https://github.com/krishnanjalikallapari152007-png/Portfolio
Date: 27 December 2026
Tool: Google Lighthouse in Chrome DevTools (Mobile Mode)

1. Lighthouse Scores

I used Google Lighthouse in Chrome DevTools with Mobile settings. I ran the test multiple times and recorded the middle result to reduce variations.

Category	Before	After
Performance	___ / 100	___ / 100
Accessibility	___ / 100	___ / 100
Best Practices	___ / 100	___ / 100
SEO	___ / 100	___ / 100

Before screenshot: Insert your first Lighthouse screenshot here.

After screenshot: Insert your second Lighthouse screenshot here.

2. Issues Found and Fixes
#	Issue	Explanation in my own words	Fix	Fixed?
1	Incorrect image file path	The profile image used a local computer path, so visitors could not access it online.	Changed the image path to a relative project path.	Yes, after verification
2	Missing image dimensions	The profile image did not have specified width and height, which can cause layout shifting.	Added width and height attributes to the image.	Yes, after verification
3	Improper image markup	The image had an incorrect closing tag and misplaced caption markup.	Corrected the image and figure HTML structure.	Yes, after verification
4	Unoptimized images	Large image files can increase loading time and affect website performance.	Resized and compressed images and converted suitable images to WebP.	Pending verification
5	Insufficient text contrast	Some muted text colors may be difficult to read against the background.	Improved text and background color contrast in CSS.	Pending verification
6	Keyboard accessibility	Interactive elements need to be accessible using keyboard navigation.	Added visible focus styles and tested navigation using Tab and Enter.	Pending verification
7	Unclear external profile link	The external GitHub profile URL needs to match the correct account.	Checked and corrected the external profile link.	Pending verification
3. Improvements Made
Corrected the profile image path.
Added image width and height attributes.
Corrected invalid image HTML markup.
Improved image optimization.
Improved text contrast.
Added visible keyboard focus indicators.
Checked external profile links.
Verified the existing page title and meta description.
4. Keyboard Accessibility Testing

I tested my portfolio website using keyboard navigation.

Tab: Checked navigation between links and buttons.
Shift + Tab: Checked reverse navigation.
Enter: Checked whether links and buttons work.
Focus visibility: Checked whether the selected element has a visible outline.

Result: [Enter your actual keyboard testing observations.]

5. WAVE Accessibility Testing

Tool used: https://wave.webaim.org/

WAVE errors before: ______
WAVE errors after: ______
Contrast errors before: ______
Contrast errors after: ______

I used WAVE to identify accessibility problems and checked the remaining issues after making improvements.

Remaining issues: [Mention any unresolved accessibility problems.]

6. Summary and Conclusion

This website audit helped me understand the importance of website performance, accessibility, SEO and good coding practices. I identified issues related to image paths, image dimensions, image optimization, text contrast and keyboard accessibility. I worked on improving the HTML structure, CSS styling and image loading of my portfolio website. I also tested the website using Lighthouse and WAVE to evaluate its quality. In the future, I plan to continue improving accessibility, optimize loading performance and make the website more user-friendly on mobile devices.

7. Project Links

GitHub Repository:
https://github.com/krishnanjalikallapari152007-png/Portfolio

Live Portfolio Website:
https://krishnanjalikallapari152007-png.github.io/Portfolio/

Audit Tool:
https://developer.chrome.com/docs/lighthouse/overview/

Accessibility Tool:
https://wave.webaim.org/