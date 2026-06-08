UCC Green Robotics Request Form - Form Only Version

Files:
- request-access.html: two-column request form
- thank-you.html: success/download page
- assets/pdf/UCC_Green_Robotics_Concept.pdf: downloadable PDF
- assets/css/ucc-green-robotics.css: shared styling used by the form pages

Deployment:
Upload this folder content to your server. Open:
request-access.html

Form:
The form uses Web3Forms with the configured access key and redirects to thank-you.html after successful submission.


Updated for Qatar Traffic Report form flow:
- request-access.html content and branding switched from UCC to Qatar Traffic Report.
- thank-you.html updated to use a Go back link to request-access.html.
- Left panel uses assets/images/qtr-traffic-bg.png.
- Replace assets/pdf/Qatar_Traffic_Report.pdf with the final report PDF before publishing.

Latest update:
- Primary QTR color changed to #d42321.
- Left panel background now uses assets/images/hero-bg.png from the uploaded image.
- Removed the left panel separator line.
- Added terms and conditions checkbox validation.
- Added terms-and-conditions.html.
- Responsive version hides the left panel and shows only the form.

Latest update v3:
- Added QMIC logo above the "Get the report" heading.
- Reduced vertical spacing between form fields to fit the logo cleanly.
- Used assets/images/qtr-traffic-bg.png as the body background.

Latest update v4:
- Removed the Web3Forms helper text under the submit button.
- Changed QMIC logo width to 110px.
- Made the body background image more visible by reducing the white overlay.

Latest update v5:
- Left panel restyled with a dark background inspired by the provided sample.
- The phrase "Qatar Traffic Report." is now highlighted in the primary red color.
- Left panel icon symbols use the primary red color while the icon boxes stay neutral/dark.

Latest update v6:
- Form right-side header updated to match the provided reference.
- Header background set to #FCFCFC.
- QMIC logo is centered inside the header area.
- Form content starts below the header.

Latest update v7:
- Removed the placeholder PDF note from the thank-you page.

Latest update v8:
- Removed placeholder body text from assets/pdf/Qatar_Traffic_Report.pdf.
- Updated thank-you page download action to force file download instead of opening the PDF in browser.

Latest update v9:
- Changed the thank-you page download action to use JavaScript blob download.
- This forces the browser to download the PDF instead of opening it in a new tab/viewer.

Latest update v10:
- Changed Download Report from an anchor link to a button that forces a blob download.
- Added assets/pdf/.htaccess for Apache/LiteSpeed hosting to send PDFs as attachments.
- Added download-report.php as a server-side fallback for PHP-capable hosting.
Note: If the site is opened locally using file:// or hosted on a platform that ignores headers, PDF behavior depends on the browser. On Apache/LiteSpeed, keep the .htaccess file inside assets/pdf.

Latest update v11:
- Removed PHP download fallback.
- Removed PDF force-download .htaccess.
- Thank-you page now opens the PDF in a new browser tab.

Latest update v12:
- Updated Web3Forms access key.
- Updated recipient to_email to abdulrahmanm@qmic.com.

Latest update v13:
- Added index.html as the main request form page.
- Updated thank-you page Go back button to index.html.
- Updated thank-you page PDF button text to "Download Report PDF".
- Updated terms page back link to index.html.
- Kept request-access.html as a compatibility copy.
