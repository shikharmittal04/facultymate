.. figure:: ./icon.png
   :alt: FacultyMate logo
   :align: center

FacultyMate
===========

.. note::
   Throughout this note, "IW" means "Institute Website" which is used here as a generic term to refer to the server/website where you would usually update the attendance in your institute.

Why do you need ``FacultyMate``?
--------------------------------

Have you felt that you are spending too much time on administrative tasks like updating attendance from your Excel sheet to IW, sending emails to parents and mentors, and reminding students about pending documents? ``FacultyMate`` is a tool designed to automate these tasks, allowing you to focus more on teaching and research.

Installation
------------

1. Download the installer from `FacultyMate <https://github.com/shikharmittal04/facultymate/releases/latest/download/FacultyMate-Setup.exe>`_.
2. Run the setup by double clicking the .exe file as usual.
3. You will get a windows warning which you can ignore. Click on "More info" and then "Run anyway".
4. Once installed, open ``FacultyMate``, go to the 🔑 Key page, and copy the Machine ID (e.g. ETXR-ZHX5-VRUW-ZEL6). Send this Machine ID to Shikhar Mittal.
5. Shikhar will reply with the activation key. Paste the key and click Activate.

Usage
-----

Currently, there are two modes of operation: ``Teacher mode`` and ``Mentor mode``. You can switch between the two modes from the top-right. In the teacher mode you can do the following:

1. *Post attendance to a server* from your own Excel sheet. An Excel sheet template is available from the software itself. Remember that column E should have registration number and column F should have student names. Class dates should start from column G. Create copies of each tab in this sheet for each of your sections. Rename the tabs to the section names. 

2. *Send low-attendance emails* to mentors of the students from your own class Excel sheet. At the end of the course, you will need to send emails to faculty members whose mentees have attendance below 75%. For this you should have an Excel sheet having all the details of **all** the students. The sheet should have the following column headers "Applicant Name", "Application Number", "Roll Number", "Learner Id", "Learning Program Plan Offered", "Fee Applicable Category", "Day of Birthdate", "Gender", "Email", "Phone", "City (Correspondence)", "District (Correspondence)", "State (Correspondence)", "Full Name", "Relationship Type", "Email", "Mobile Phone", "Section", "Mentor", and "Section Coordinator".

In mentor mode, 

1. *Send low-attendance emails* to parents if their ward's attendance in one or more subjects is below 75%. An Excel sheet template is available from the software itself. It should have the following column headers "Application Number", "Student Name", "Learner Email", "Parent Name", and "Parent Email".

2. *Send pending-documents email* to mentees about any pending registration-related documents. The Excel sheet would be available to you from the dean. The excel sheet will have the following column headers "Application Number", "Candidate Name", "Course Name", "Roll Number", and "Remarks". The Remarks column will have the details of the pending documents. A blank Remarks cell or 'Documentation complete' means nothing is pending.


Terms & Conditions
------------------

© 2026 Shikhar Mittal. All rights reserved.

1. Activation key: The installer may be downloaded freely, but using ``FacultyMate`` requires a valid activation key purchased from the author, or a trial key the author has issued. Each key is for one computer.

2. Restrictions: You may not resell, redistribute, modify, decompile or reverse-engineer the software, or share activation keys.

3. Independent software: ``FacultyMate`` is an independent tool made by a faculty member. It is not an official product of your institute, and is not endorsed by them.

4. No warranty: The software is provided "as is", without warranty. The author is not liable for any loss arising from its use, including errors in data entered into IW or emails sent. Users remain responsible for checking what they submit and send.

5. Your data: ``FacultyMate`` runs on your computer and sends no personal or student data to the author. How it handles data is described in the Privacy & Data section below.

Contact: drshikharmittal04@gmail.com


Privacy & Data
--------------

``FacultyMate`` runs entirely on your own computer. It never sends your passwords, your students' data or any information about how you use it to the developer or to anyone else.

``FacultyMate`` is an independent tool made by a faculty member. It is not an official institute product.

**What FacultyMate handles**

- *Your IW sign-in.* You sign in yourself, in the browser window ``FacultyMate`` opens. ``FacultyMate`` never sees or stores your password. Like any browser, that window remembers that you are signed in.
- *Your email.* Emails go through the Outlook app on your computer, from your own account. ``FacultyMate`` never asks for an email password.
- *Student data.* Names, registration and application numbers, attendance, email addresses, parents' names and emails, and pending documents. It is read from the Excel sheets you choose, and from IW when a task needs it, and is used only for the task you start.
- *Your activation key.* It is checked on your computer; nothing is sent anywhere to activate it.

**What is kept on your computer**

Everything below is kept in your Windows profile, in the folder `%APPDATA%\FacultyMate`:

- *Settings*: where your Excel sheets are, column choices, email wording and your signature.
- *Your activation key*.
- The browser's signed-in IW session.
- *Reports and logs* of each run, which list student names and what was done.
- *Diagnostics*, saved only when something goes wrong on IW: a screenshot and details of that page, which may show student names.

``FacultyMate`` never changes your Excel sheets; it only reads them.

**When FacultyMate uses the internet**

- *IW*, to post attendance or read your mentees' attendance: the same pages you use by hand.
- *Outlook*, which sends your emails through your institute account as usual.
- *Update check.* ``FacultyMate`` reads a small file on its GitHub releases page to see whether there is a new version, or updated instructions for finding things on IW's pages. It downloads a new installer only if you choose to update. Nothing about you is sent. You can turn this off in Settings, under Updates.

Nothing else. There is no telemetry, analytics or crash reporting, and no data is shared or sold.

**Your responsibilities**

The student and parent data belongs to the institute, and you remain responsible for it under institute rules and the Digital Personal Data Protection Act, 2023.

- Install ``FacultyMate`` only on a computer you use yourself, and lock it when you step away.
- Check emails before they go out. By default they are saved to your Outlook Drafts.
- If you send a diagnostics folder when asking for help, look at the screenshot first, as it may show student details.

**Removing your data**

Settings, "Forget IW sign-in" removes the saved IW sign-in. Uninstalling ``FacultyMate`` removes the program; to remove everything else, also delete the `%APPDATA%\FacultyMate` folder. Nothing is held anywhere else, so there is nothing else to delete.

**Questions and changes**

Write to drshikharmittal04@gmail.com. If a future version changes how data is handled, this note will be updated and the change mentioned in the release notes.
