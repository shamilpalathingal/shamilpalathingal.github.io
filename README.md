# How to update my website

You can do all of this in a web browser, for free. You don't need Claude or any coding.

- **My website:** https://shamilpalathingal.github.io
- **My details file:** https://github.com/shamilpalathingal/shamilpalathingal.github.io/edit/main/_data/details.yml

Almost everything you will want to change is in the details file. Save it, and the whole website updates.

## Before you start

1. Go to https://github.com and sign in as **shamilpalathingal**. If GitHub says "Fork this repository", you are signed in to a different account.
2. Keep your GitHub password and recovery codes somewhere safe. This account is what keeps your website yours.
3. Everything you upload can be seen by anyone. Never upload a file that shows your phone number, home address, ACCA registration number or date of birth.

## How to change something

1. Open the [details file](https://github.com/shamilpalathingal/shamilpalathingal.github.io/edit/main/_data/details.yml). It opens ready to edit.
2. Change only the words between the "quote marks". Keep the marks, and keep the spaces at the start of each line.
3. Click the green **Commit changes...** button, then **Commit changes** again. "Commit" means save.
4. Wait up to 10 minutes, then refresh your website.

## When you pass SBL

Do this once ACCA has confirmed that you are an affiliate.

1. Open the [details file](https://github.com/shamilpalathingal/shamilpalathingal.github.io/edit/main/_data/details.yml).
2. Find this line near the top:

   ```
   acca_status: "waiting"
   ```

3. Change it to this:

   ```
   acca_status: "affiliate"
   ```

4. Save it with **Commit changes...**

That one word changes the ring to 13 of 13, "ACCA finalist" to "ACCA Affiliate", the SBL notes, the recruiter view, the CV section and the description people see when you share the link.

Then replace your CV file, using the steps below. The PDF does not change by itself.

Don't write "ACCA" after your name until you are a full member.

If you need to sit SBL again, use `"studying"` instead. The website will then say that your final paper is in progress.

## Add a certificate

1. Open the [details file](https://github.com/shamilpalathingal/shamilpalathingal.github.io/edit/main/_data/details.yml) and find the last certificate, Xero.
2. Click at the end of its `cv_line` line and press Enter twice. Delete any spaces that GitHub adds to the new line.
3. Paste this, then change the words between the quote marks:

   ```
     - name: "Certificate name"
       note: "Who gave it, 2027"
       cv_line: "Certificate name (2027)"
   ```

4. Check that the dash lines up with the dashes above it, then save.

**To let people open the certificate**, first [upload the file](https://github.com/shamilpalathingal/shamilpalathingal.github.io/upload/main). Then add one more line under `cv_line`, using the exact file name:

```
    file: "my-certificate.pdf"
```

A "View certificate" button appears on that card.

## Replace your CV

1. Update your own CV document and take out your phone number.
2. Save it as a PDF with exactly this name: `Mohammed-Shamil-P-CV.pdf`
3. Open the [upload page](https://github.com/shamilpalathingal/shamilpalathingal.github.io/upload/main) and drag the PDF in.
4. Click **Commit changes**. The new file replaces the old one.
5. After about 10 minutes, press **Download CV** on your website and check the file.

If the text of your CV changed too, update the CV summary and jobs in the details file.

## Add a job

In the details file, find `jobs:`. Copy the whole Junior Accountant job, from `- title` to its last point, and paste it above the first one. Change the words, then save. Also check these lines in the same file, because they may no longer be true: `availability`, `availability_short`, `looking_for`, `target_role`, `cv_summary` and the steps under `path`.

## If something goes wrong

**The website did not change.** Wait 10 minutes and refresh. Then open the [Actions page](https://github.com/shamilpalathingal/shamilpalathingal.github.io/actions). A green tick means it worked. A red cross means there is a small typing mistake in the details file, usually a missing quote mark or a missing space. Your website keeps showing the last good version until you fix it.

**The ACCA status did not change.** Check the spelling. It must be `waiting`, `studying` or `affiliate`.

**You want the old version back.**

1. Open the [history of the details file](https://github.com/shamilpalathingal/shamilpalathingal.github.io/commits/main/_data/details.yml) and click the last change that was right.
2. Click the three dots at the top right of the file, then **View file**.
3. Copy all the text.
4. Open the details file for editing, delete everything, paste and save.

## Ask a free AI for help

A free AI chat, such as the free version of Claude, can make the change for you. Copy everything in the details file and send it with this message:

> This is the details file for my website. Please make this change: [say what you want]. Keep the format, the quote marks and the spaces exactly the same, and give me the whole file back so I can paste it.

Paste the answer over the old text in the details file and save. Read it before you save, and check that nothing was added that isn't true.

This works for anything in the details file. The design, the skills cards, the EY Forage section and the list of ACCA papers are in `index.html`, which is long and easier to change with help.
