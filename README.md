# Customer-Problem-Handover-Log ✍️
An AI-assisted log that replaces a complaint book at a district water-utility office.

**Business Problem:**
Complaints a cashier cannot solve are written in a book and passed on by word of mouth. Nobody can see who filed it, who holds it, or how long it has been open.

**Solution:** 🧠
A Google Form connected to Google Sheet feeds a Make workflow. Gemini adds a category and a one-sentence summary, and the row is marked Processed. Incomplete records go to a "Needs fixing" tab, and the run carries on.

![Workflow](https://github.com/cathedralzeyeh0-code/Customer-Problem-Handover-Log/blob/main/Workflow%20diagram.png)
![Sheet1](https://github.com/cathedralzeyeh0-code/Customer-Problem-Handover-Log/blob/main/Sheet1%20after%20run.png)
![Sheet2](https://github.com/cathedralzeyeh0-code/Customer-Problem-Handover-Log/blob/main/Sheet%202%20after%20run.png)

**Tools**🛠️
Google Forms, Google Sheets, Make, Gemini.

**Test Run**🔄️
8 records, 7 processed, 1 quarantined, 9 seconds.

**Estimated Value** 📈
About 117 staff hours a year (my estimates, not measured; a pilot would count them).

**Limits**⚠️
- Needs staff to use the form
- Records problems, does not fix them
- AI tags need a spot check.


**ALL DATA IS MADE UP**
