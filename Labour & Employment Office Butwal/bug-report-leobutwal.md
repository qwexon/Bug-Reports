# Bug Report — Labor and Employment Office Butwal (leobutwal.gov.np)

**Tester:** Bipul Kunwar
**Date:** Apr 2026
**Environment:** Chrome / Desktop
**Site:** https://www.leobutwal.gov.np

---

* **Bug Report ID:** BR-001
* **Title:** Page title remains in Nepali on English version
* **Desc:** When switching to English using the language flag, the page title and heading on the Notice page still displays in Nepali instead of English.
* **Steps:**
  1. Go to https://www.leobutwal.gov.np
  2. Click the English flag to switch language
  3. Navigate to the Notice page
  4. Observe the browser tab title and page heading
* **Actual Result:** Page title and heading shows "सूचना!" (Nepali)
* **Expected Result:** Page title and heading should display in English (e.g. "Notice!")
* **Severity:** High
* **Priority:** High

---

* **Bug Report ID:** BR-002
* **Title:** 'Acts/Rules' menu item missing from English navigation
* **Desc:** The English version of the navigation menu is missing the 'Acts/Rules' item which is visible in the Nepali version, making that section inaccessible to English users.
* **Steps:**
  1. Go to https://www.leobutwal.gov.np
  2. Click the English flag to switch language
  3. Observe all items in the top navigation menu
  4. Compare with the Nepali navigation menu
* **Actual Result:** 'ऐन/नियम' (Acts/Rules) menu item is completely absent from the English navigation
* **Expected Result:** All menu items including 'Acts/Rules' should be visible in the English navigation
* **Severity:** High
* **Priority:** High

---

* **Bug Report ID:** BR-003
* **Title:** Office submenu links drop user back to Nepali language
* **Desc:** Clicking on submenu items under 'Office' (Organizational Structure, Employee Details) while in English mode redirects to Nepali pages because the links don't carry the ?lang=en parameter.
* **Steps:**
  1. Switch to English using the language flag
  2. Hover over 'Office' in the navigation menu
  3. Click 'Organizational Structure' or 'Employee Details'
  4. Observe the page language
* **Actual Result:** Page opens in Nepali (URL has no ?lang=en)
* **Expected Result:** Page should open in English with ?lang=en in the URL
* **Severity:** High
* **Priority:** High

---

* **Bug Report ID:** BR-004
* **Title:** 'Civil Code' card is duplicated on the homepage
* **Desc:** The 'Civil Code' quick action card with a 'Get started' button appears twice consecutively on the homepage, indicating a copy-paste error in the CMS.
* **Steps:**
  1. Switch to English
  2. Go to the homepage
  3. Scroll down to the quick-action cards section
  4. Observe the 'Civil Code' card
* **Actual Result:** 'Civil Code' card appears twice in a row — exact duplicate
* **Expected Result:** Each card should appear exactly once
* **Severity:** Medium
* **Priority:** Medium

---

* **Bug Report ID:** BR-005
* **Title:** 'Check All' text in Downloads section is not a clickable link
* **Desc:** At the bottom of the 'New Download' section on the homepage, the text 'Check All' appears to be a link but is plain unclickable text with no href attached.
* **Steps:**
  1. Go to the homepage
  2. Scroll down to the 'New Download' section
  3. Locate 'Check All' at the bottom of the section
  4. Click on it
* **Actual Result:** Nothing happens — 'Check All' is plain text, not a hyperlink
* **Expected Result:** Should navigate to a full list of downloadable files
* **Severity:** Medium
* **Priority:** Medium

---

* **Bug Report ID:** BR-006
* **Title:** Download page content not translated to English
* **Desc:** Navigating to the Downloads page while in English mode still shows all file names and table content in Nepali, with no English translations provided.
* **Steps:**
  1. Switch to English using the language flag
  2. Click 'Downloads' in the navigation menu
  3. Observe the file names and table content
* **Actual Result:** All file names and content are in Nepali only
* **Expected Result:** File names and labels should be translated to English
* **Severity:** Medium
* **Priority:** Medium

---

* **Bug Report ID:** BR-007
* **Title:** Contact page does not switch to English
* **Desc:** Clicking 'Contact' in the English navigation opens the contact page entirely in Nepali — headings, labels, and form fields are all untranslated.
* **Steps:**
  1. Switch to English using the language flag
  2. Click 'Contact' in the navigation menu
  3. Observe the page content and form labels
* **Actual Result:** Contact page opens entirely in Nepali
* **Expected Result:** Contact page should display in English including all headings and form field labels
* **Severity:** Medium
* **Priority:** Medium

---

* **Bug Report ID:** BR-008
* **Title:** English Labor Suppliers page is missing 19 records compared to Nepali version
* **Desc:** The English version of the Labor Suppliers page only shows 15 entries while the Nepali version has 34 entries — 19 records are missing, making the English page severely outdated and incomplete.
* **Steps:**
  1. Open https://www.leobutwal.gov.np/registered-manpower-suppliers-in-butwal/ (Nepali)
  2. Count total number of rows in the table (34 rows)
  3. Switch to English version: https://www.leobutwal.gov.np/4781-2/?lang=en
  4. Count total number of rows in the table
* **Actual Result:** English page shows only 15 entries
* **Expected Result:** English page should show the same 34 entries as the Nepali version
* **Severity:** High
* **Priority:** High

---

* **Bug Report ID:** BR-009
* **Title:** Labor Suppliers English page has mixed Nepali/English content in table
* **Desc:** On the English version of the Labor Suppliers page, table column headers are in English but all data values (company names, addresses, dates) remain in Nepali script.
* **Steps:**
  1. Go to https://www.leobutwal.gov.np/4781-2/?lang=en
  2. Observe the table headers (e.g. 'Organization', 'Address')
  3. Observe the data inside the table rows
* **Actual Result:** Headers are in English but all row data is in Nepali script
* **Expected Result:** All content should be consistent — either fully in English or clearly labelled
* **Severity:** Medium
* **Priority:** Medium

---

* **Bug Report ID:** BR-010
* **Title:** Row 1 in Labor Suppliers English table contains wrong data
* **Desc:** The first row of the Labor Suppliers English table contains data about 'Registered Trade Unions' instead of a labor supplier company — entirely wrong content for this table.
* **Steps:**
  1. Go to https://www.leobutwal.gov.np/4781-2/?lang=en
  2. Look at Row 1 (S.N. १) in the table
* **Actual Result:** Row 1 shows 'हाल सम्म दर्ता भएका ट्रेड युनियनहरु' (Registered Trade Unions) — wrong content
* **Expected Result:** Row 1 should show a valid labor supplier company entry
* **Severity:** High
* **Priority:** High

---

* **Bug Report ID:** BR-011
* **Title:** Registered Trade Unions page shows a scanned image instead of actual data
* **Desc:** The Registered Trade Unions page only displays a low-resolution scanned image of a document rather than a proper structured table, making the data inaccessible, unsearchable, and not screen-reader friendly.
* **Steps:**
  1. Switch to English
  2. Click 'Registered Trade Unions' in the navigation menu
  3. Observe the page content
* **Actual Result:** Page shows only a scanned image of a document — no text data, no table
* **Expected Result:** Data should be presented as an accessible HTML table or structured list
* **Severity:** Medium
* **Priority:** High

---

* **Bug Report ID:** BR-012
* **Title:** Multiple labor supplier entries have empty renewal date fields
* **Desc:** At least 8 rows in the Labor Suppliers table have completely blank renewal date cells with no indication of whether the registration is expired, pending renewal, or simply not yet renewed.
* **Steps:**
  1. Go to https://www.leobutwal.gov.np/registered-manpower-suppliers-in-butwal/
  2. Scroll through the 'Renewed Date' column
  3. Observe rows 23, 25, 26, 27, 28, 29, 30, 31
* **Actual Result:** Renewal date cells are blank for multiple entries
* **Expected Result:** Cells should show a date, 'Pending', 'N/A', or 'New Registration' for clarity
* **Severity:** Medium
* **Priority:** Medium

---

* **Bug Report ID:** BR-013
* **Title:** Contact page map points to wrong location (Social Security Fund instead of Labor Office)
* **Desc:** The embedded Google Map on the Contact page is pointing to 'Social Security Fund, Butwal' instead of the Labour and Employment Office, Butwal — a different government building entirely.
* **Steps:**
  1. Go to the Contact page
  2. View the embedded Google Map
  3. Check the map query in the iframe src URL
* **Actual Result:** Map points to 'सामाजिक सुरक्षा कोष' (Social Security Fund, Butwal)
* **Expected Result:** Map should point to Labour and Employment Office, Butwal
* **Severity:** High
* **Priority:** High

---

* **Bug Report ID:** BR-014
* **Title:** Address ward number is inconsistent between Contact section and Footer
* **Desc:** The office address shows two different ward numbers on the same page — the contact details section says Ward 04 while the footer says Ward 03 for the same office.
* **Steps:**
  1. Open the Contact page
  2. Read the address in the contact details section (Ward 04)
  3. Scroll down to the footer
  4. Read the address in the footer (Ward 03)
* **Actual Result:** Contact section says "Butwal sub metropolitan city – 04", footer says "– 03"
* **Expected Result:** Address should be consistent throughout the entire website
* **Severity:** Medium
* **Priority:** Medium

---

* **Bug Report ID:** BR-015
* **Title:** Footer copyright year is outdated (shows 2020)
* **Desc:** The footer on every page of the website displays '© 2020 Copyright' which is 6 years out of date, reducing the credibility of the government website.
* **Steps:**
  1. Open any page on the website
  2. Scroll to the bottom footer area
  3. Observe the copyright text
* **Actual Result:** Footer shows '© 2020 Copyright'
* **Expected Result:** Copyright year should reflect the current year (2026)
* **Severity:** Low
* **Priority:** Low

---

* **Bug Report ID:** BR-016
* **Title:** Footer social media section has an unlinked image with no alt text
* **Desc:** An unnamed image (unnamed.png) appears in the Social Media section of the footer with no alt text, no hyperlink, and no visible purpose — this fails basic accessibility standards.
* **Steps:**
  1. Scroll to the footer of any page
  2. Look at the 'Social Media' section
  3. Observe the image above the Facebook icon
* **Actual Result:** Image appears with no alt text, no link, and no context
* **Expected Result:** Image should have descriptive alt text and ideally link to a social media profile
* **Severity:** Low
* **Priority:** Low

---

* **Bug Report ID:** BR-017
* **Title:** News titles on homepage are not translated when English is selected
* **Desc:** The 'News/Notice' section on the homepage continues to show all article titles in Nepali script even when the English language is selected, providing no value to English-language users.
* **Steps:**
  1. Switch to English using the language flag
  2. Go to the homepage
  3. Scroll to the 'News/Notice' section
  4. Observe the article titles
* **Actual Result:** All news titles are in Nepali script
* **Expected Result:** News titles should be translated to English or at minimum show bilingual titles
* **Severity:** Medium
* **Priority:** Medium

---

* **Bug Report ID:** BR-018
* **Title:** Home navigation link uses HTTP instead of HTTPS
* **Desc:** The 'Home' link in the navigation menu uses an insecure HTTP URL (http://leobutwal.gov.np) instead of the secure HTTPS version, which can cause browser security warnings and is a bad practice for a government website.
* **Steps:**
  1. Open any page on the website
  2. Inspect the 'Home' link in the navigation menu
  3. Check the href attribute value
* **Actual Result:** Home link points to http://leobutwal.gov.np (non-secure)
* **Expected Result:** Home link should point to https://leobutwal.gov.np (secure HTTPS)
* **Severity:** High
* **Priority:** High
