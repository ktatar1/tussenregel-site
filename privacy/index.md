---
title: Privacy policy
permalink: /privacy/
---

# Privacybeleid / Privacy policy – Tussenregel

Last updated: 31 December 2026

## Who we are

Tussenregel is an app that helps people aged 16 or older prepare for the Dutch Staatsexamen NT2 Programma I (B1). It is made by Ömer Kaan Tatar, an independent developer in the Netherlands.

Ömer Kaan Tatar is the controller of your personal data under the General Data Protection Regulation (GDPR). For any question about your data, email privacy@tussenregel.nl.

Tussenregel is independent. It is not made by, or connected to, DUO or the College voor Toetsen en Examens.

## What data we process and why

We process only what the app needs to work. You can use Tussenregel without giving your name or email address: the app creates a trial account without registration. This account does not show us your name, but it has its own code, and your texts and practice history are linked to that code. We therefore treat all of it as personal data.

| Data | Example | Why we need it | Legal basis (GDPR) |
| --- | --- | --- | --- |
| Account ID | A random code linked to your phone | To keep your practice and progress together | Contract (art. 6(1)(b)) |
| Your settings | App language, translation language, exam date, study days, goal | To show the app in your language and plan your practice | Contract (art. 6(1)(b)) |
| Your texts | The texts you write in a writing task | To keep your work and give you feedback | Contract (art. 6(1)(b)); for sending them to the AI: your consent (art. 6(1)(a)) |
| Your reading answers | The answers you choose at a reading text, and whether they are right | To show your result and the explanation | Contract (art. 6(1)(b)) |
| Practice history | Which tasks and reading texts you opened and finished, when you answered each reading question, how long you practised, and the last day you used the app | To show your progress and plan your practice | Contract (art. 6(1)(b)) |
| Feedback results | Corrections, scores per rating aspect, the kinds of mistakes you make | To show your feedback and progress, and to give better feedback on your next text | Contract (art. 6(1)(b)) |
| Consent record | Whether you gave or withdrew permission for AI feedback, and when | To show that we asked for and respected your permission | Legal obligation (art. 6(1)(c), GDPR art. 7(1)) |
| Problem reports | Task, screen, reason, your comment, app version and build | To fix errors in the app and its content | Legitimate interest (art. 6(1)(f)) |
| Test version: your invitation | Your email address, and your name if we have it | To invite you to the test version through Apple's TestFlight | Legitimate interest (art. 6(1)(f)) |
| Test version: your feedback | Screenshots and comments you send through TestFlight, crash reports, and emails to us | To find and fix problems before the app is released | Legitimate interest (art. 6(1)(f)) |
| Connection data | IP address and app or device information of your sign-in to the trial account | To keep you signed in and the app secure | Legitimate interest (art. 6(1)(f)) |
| Technical logs | Time of a request, IP address, error codes, and when your account asked for AI feedback; no text you wrote | To keep the app working and secure, and to limit AI use per account | Legitimate interest (art. 6(1)(f)) |

**What you must give and what you can choose.** The app needs the account ID, your language, your goal, your study days, your practice history and your connection data to work; without them you cannot use it. The rest is your choice. You can say that you do not know your exam date yet; the app then cannot plan towards it. Without permission for AI feedback, you can still write and your texts are kept, but you get no feedback on them. Problem reports and test feedback are always optional.

**Problem reports.** If you use "Probleem melden", we store the task and screen, the reason and comment you chose, and the app version. If you tick "Mijn tekst meesturen", the report also links to your text and its feedback; we never make a copy of your text. Reports are deleted together with your account.

**Test version.** We invite testers by email through TestFlight, an app by Apple. Apple gets your email address for the invitation. Apple also shows us information about the test, such as whether you installed the app, how often you opened it, your device, its system version and language, and crashes. With TestFlight feedback Apple also sends technical details of your phone, such as the time zone, the mobile provider, the battery level and the free storage. What you send with TestFlight goes through Apple to us; [Apple's privacy policy](https://www.apple.com/legal/privacy/) applies to what Apple does with it. A screenshot can show your text, so check it before you send it.

We do not use your data for advertising, we do not sell it, and we do not build a profile of you for anyone else. The app contains no analytics or advertising trackers.

Please do not write sensitive personal details (for example health information or your citizen service number) in practice texts. Please do not write about real people either, such as the name, address or health of a family member, neighbour or colleague. The tasks never ask for real details; invented ones work just as well.

**On your phone.** The app also keeps some data on your phone: your settings, your sign-in to the trial account, which feedback you have opened, a copy of a text you have not handed in yet, and reading answers that have not reached our server yet. The copy of a text is removed when you hand it in. A reading answer is removed when our server has it.

## AI feedback on your writing

Before your first text is sent for AI feedback, the app asks for your permission. Without it, no text is sent to the AI. You can withdraw your permission at any time in Settings → Meer → Account → AI-feedback. Texts are then no longer sent to the AI. Your texts and the feedback you already received stay until you delete your account. Texts you hand in while AI feedback is off are kept, and get feedback once you turn it on again. A feedback request that is already being processed at that moment may still finish, including its one automatic retry and the follow-up check.

When you hand in a writing task, your text is sent to an AI model that finds errors and suggests corrections. The scores themselves are calculated by our own software, following the official rating aspects. The AI does not decide your score.

If you rewrite a sentence after the feedback, our own software checks it first. If it cannot decide, your new sentence is sent to the AI too.

- **Model:** Claude by Anthropic, used through Amazon Bedrock (Amazon Web Services).
- **Location:** processed only in the European Union, through Amazon's EU inference route starting in Frankfurt, Germany.
- **What we send with a text:** the task, your text, the language for the explanations, and up to three kinds of mistakes you often make (for example "word order").
- **What we sometimes send in a second request:** single sentences from your text with the changes the AI proposed, to check those changes.
- **What we send with a rewritten sentence:** your new sentence, the original sentence, the mistake with our correction, the corrected sentence, the rule, and the language for the explanation.
- **What we do not send:** your account ID or email address. The AI does see everything you write in the text itself.
- **No training:** your texts are not used to train AI models.
- **No storage at the AI provider:** Amazon Bedrock does not keep your text after it has answered; request logging is turned off.

AI feedback can be wrong. It is a practice estimate, not an official exam score.

**Reading.** Your reading answers are not sent to the AI. Our own software checks whether they are right.

## Where your data is stored and who processes it

The data from the app is stored in the European Union, in Frankfurt (Germany). For this data we use two processors, each under a data processing agreement as the GDPR requires.

| Processor | What they do for us | Where |
| --- | --- | --- |
| Supabase | Database, sign-in for the trial account, server functions | EU, Frankfurt (Germany) |
| Amazon Web Services (Amazon Bedrock) | Runs the AI model that checks your writing | EU, through Amazon's EU inference route |

Some of our processors' support teams and sub-processors are outside the European Economic Area (for Supabase: the United States and Singapore). When they can access personal data from there, that transfer is covered by the EU Standard Contractual Clauses in their data processing agreements.

**Email to us.** Email to our tussenregel.nl addresses does not go through the app. Two services handle it, and both can process it outside the European Union:

- **ImprovMX** (ImprovMX Incorporated, United States) forwards the email to our mailbox. According to ImprovMX, it receives the email in France, deletes it once it is delivered, and uses servers in France and in the United States to send it on. By default it keeps a log for 7 days, with details such as the sender, the recipient and the subject.
- **Gmail** (Google Ireland Limited) keeps the email in our mailbox. According to Google, it has servers around the world, and data can be processed outside your country. For transfers outside the European Economic Area, Google says it relies on decisions of the European Commission that a country protects data well enough, and on the EU Standard Contractual Clauses.

The app is distributed by Apple: the test version through TestFlight, later versions through the App Store. Apple's own privacy policy applies to them and to your device.

## How long we keep your data

- **While you use the app:** we keep your settings, texts and feedback so your progress stays available.
- **Delete your account any time:** Settings → Meer → Account → delete. This removes your account and all data linked to it straight away, also the texts and answers kept on your phone. It cannot be undone. Your app settings, such as language and appearance, stay on your phone until you remove the app.
- **Accounts that are not used:** if you do not open the app for 90 days, we delete your account and all data linked to it. A deleted account cannot be brought back. Removing the app from your phone does not delete your account straight away; delete it in the app first if you want that.
- **Test version:** your email address is in our list of testers until you ask us to remove it or the test ends. We delete the emails and TestFlight feedback we have from the test at the latest three months after the test ends. Your invitation, TestFlight feedback and emails are not linked to your account in the app, so deleting your account does not remove them. Email us, and we delete what we have sooner. Apple keeps TestFlight feedback for up to one year under its own policy.
- **Connection data:** the data of your sign-in is kept until your account is deleted.
- **Technical logs:** request logs are kept for 1 day. The record of when your account asked for AI feedback (no text) is cleared of entries older than 2 days each time you ask for feedback again, and removed completely when you delete your account. The date of each feedback and a count per day stay until you delete your account.
- **Consent record:** kept as long as your account exists, deleted with it.
- **Backups:** we keep no database backups, so deleted data is gone straight away.

## Your rights

Under the GDPR you have the right to:

- see the personal data we hold about you (access);
- have wrong data corrected;
- have your data deleted, which you can do yourself in the app;
- receive your data in a common format (data portability);
- withdraw your consent for AI feedback (in the app: Settings → Meer → Account → AI-feedback);
- object to processing based on our legitimate interest;
- ask us to restrict processing.

Email privacy@tussenregel.nl to use any of these rights. Because your account has no name or email address, we may ask you for details that only your app can show, such as when you started and which tasks you did, to find your data.

We answer within one month. If a request is complex, or if we get many requests, we may need up to two more months. We then tell you within the first month, and explain why. If we cannot do what you ask, we also tell you why within one month, and you can complain to the authority below.

If you are not happy with how we handle your data, you can complain to the Dutch Data Protection Authority, the [Autoriteit Persoonsgegevens](https://www.autoriteitpersoonsgegevens.nl).

## Age, security and changes

**Age.** Tussenregel is for people aged 16 or older who prepare for the state exam.

**Security.** Data is encrypted in transit. Each account can only reach its own data, which the database enforces. Access to the systems that store or process your data (Supabase and Amazon Web Services) and to our code (GitHub) is limited and protected with two-factor authentication.

**Changes.** When this policy changes, we update this page and the date at the top. If a change is important for you, we also tell testers by email, if we have their address. If a change needs your permission, we ask for it first.

**Contact.** Ömer Kaan Tatar, privacy@tussenregel.nl. For help with the app: support@tussenregel.nl.
