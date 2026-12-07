# Customer-Problem-Handover-Log
An AI-assisted log that replaces a complaint book at a district water-utility office.

**Problem:** Complaints a cashier cannot solve are written in a book and passed on by word of mouth. Nobody can see who filed it, who holds it, or how long it has been open.

**Solution:** A Google Form connected to Google Sheet feeds a Make workflow. Gemini adds a category and a one-sentence summary, and the row is marked Processed. Incomplete records go to a "Needs fixing" tab, and the run carries on.

![Workflow](Workflow diagram.png)
