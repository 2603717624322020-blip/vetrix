# Case Book

**One-line pitch:** Helps my friend's mom at the police station store, search, and manage theft cases, public complaints, and evidence on one phone.

## 1. The person and the problem

**Person:** My friend's mom, who works at a police station.

**Pain:** Finding old theft records and managing handwritten registers is difficult and takes time every day.

## 2. When and where they use it

At the police station during her duty hours, on her phone, to find or add case details within seconds.

## 3. Features (most important first)

1. Case Records: Add and save incident details digitally (case number, date, location, incident type, entry details, and case status).
2. Smart Search: Find old cases using name, place, date, case number, and available details.
3. Evidence Upload: Attach photos and documents to case records.

## 4. The story of use

1. Your friend's mom is at the police station during duty hours and opens Case Book on her phone.
2. She uses Smart Search, enters the theft location and date, and taps Search.
3. She sees the matching theft cases with case number, date, location, incident type, entry details, case status, and attached photos or documents.
4. She gets the case details in seconds instead of searching through piles of handwritten registers.

## 5. What the app remembers

All saved cases, including case number, date, location, incident type, entry details, case status, and attached photos or documents.

Sample cases (fictional demo records):
- Case 1: CB-001 | 12-10-2026 | Sulur | Bike Theft | A motorcycle was reported missing from a parking area. | Under Investigation
- Case 2: CB-002 | 18-10-2026 | Coimbatore | Mobile Theft | A mobile phone was reported missing at a bus stand. | Pending
- Case 3: CB-003 | 25-10-2026 | Peelamedu | House Theft | Household valuables were reported missing from a residence. | Closed

## 6. Checks

**Check 1: Search Old Theft Case**
- Start: Open an empty app. Add cases CB-001 (12-10-2026, Sulur, Bike Theft, A motorcycle was reported missing from a parking area., Under Investigation), CB-002 (18-10-2026, Coimbatore, Mobile Theft, A mobile phone was reported missing at a bus stand., Pending), and CB-003 (25-10-2026, Peelamedu, House Theft, Household valuables were reported missing from a residence., Closed).
- Do: Enter location "Sulur" and date "12-10-2026" in Smart Search and click Search.
- See: The app displays case CB-001, with incident type "Bike Theft", location "Sulur", date "12-10-2026", and status "Under Investigation".

**Check 2: Add a New Case with Evidence**
- Start: Open an empty app. Add cases CB-001, CB-002, and CB-003.
- Do: Click Add New Case, enter case number "CB-004", date, location, incident type, details, and status. Attach a sample photo or document and click Save.
- See: The app displays a success message, saves case CB-004, and shows the attached file in the case details.

**Check 3: Empty case number or location shows an error**
- Start: Open an empty app.
- Do: Click Add New Case, leave Case Number and Location empty, and click Save.
- See: The empty fields turn red and the app shows "Case Number and Location are required. Please fill in the missing fields before saving." No case is saved.

## 7. Edge cases

- Empty required fields: If Case Number or Location is empty on Save, show "Case Number and Location are required. Please fill in the missing fields before saving.", highlight empty fields in red, keep entered details, and do not save.
- Zero or invalid input: If the date is invalid, show "Please enter a valid date." If the case number is invalid, show "Please enter a valid case number." Reject letters where only numbers are allowed, and do not accept zero as a valid date or case number. Do not save until corrected.
- 100 cases: Show 10 cases per page with Next and Previous buttons.

## 8. Look and feel

Fast, simple, professional (clean navy-blue and white).

## 9. Not doing

- No login or password authentication.
- No sharing case records with other police officers or users.
- No syncing or transferring saved records to other phones.

## 10. Later

- Sharing case records with other police officers and syncing records across phones.
