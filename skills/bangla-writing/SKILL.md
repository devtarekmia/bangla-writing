---
name: bangla-writing
description: Use when writing, translating, rewriting or reviewing Bengali (Bangla, bn, বাংলা) text for readers in Bangladesh, such as app and website text, translation files, buttons, error messages, help articles, invoices, receipts, accounting screens, or Hajj, Umrah and travel agency text. Also use when Bengali sounds translated, bookish or stiff, or when one thing has two Bengali names.
---

# Bangla writing

Write Bengali the way people in a Dhaka office say it. One test decides every word: **would the person at the next
desk say it aloud?** They say পেমেন্ট and সেভ, and they also say খরচ and বাকি. Write what they say, whichever language
the word came from.

## Steps

1. Work out what the text tells the reader or asks them to do. Write that in Bengali, not the English word by word.
2. Read the word list for your subject before you write. The words a translator reaches for first are often in its
   **Not** column.
3. For a word in no list, use "Words in no list" below.
4. Read the result aloud, then go through "Before you finish".

The user's own instructions and a glossary the project keeps win over this skill.

| Subject | Word list |
| --- | --- |
| Buttons, forms, messages, lists, pages, statuses | [words/screens.md](words/screens.md) |
| People, users, login, roles, permissions | [words/people-and-access.md](words/people-and-access.md) |
| Payments, prices, sales, cash, balances | [words/money.md](words/money.md) |
| Ledger, bills, statements, profit | [words/books.md](words/books.md) |
| Trips, bookings, seats, rooms, Hajj and Umrah | [words/hajj-umrah.md](words/hajj-umrah.md) |
| Documents, printing, receipts | [words/documents-and-print.md](words/documents-and-print.md) |

Any app text needs `screens.md` as well as the list for its subject.

## Words in no list

- If office staff say the English word, write it in Bengali letters: সাবস্ক্রিপশন, রিনিউ, নোটিফিকেশন, ব্যাকআপ, আপডেট, লিংক.
- If they say a Bengali word, keep it: খরচ, বাকি, তারিখ, কারণ, ছবি, মোট, খাবার, মেয়াদ.
- A word met only in textbooks, notices or translated software fails the test: সংরক্ষণ, অনুসন্ধান, প্রাকদর্শন, ঐচ্ছিক.
- Short names people read as letters stay in English letters: PDF, QR, ZIP, NID, B2B.
- Write for Bangladesh, not West Bengal: পানি, not জল.
- One thing has one name, on every screen, in help and in print.

## Sentence patterns

| Text | Pattern | Example |
| --- | --- | --- |
| Button, or a menu entry that acts at once | a polite instruction | রুম সেভ করুন |
| Page title, or a menu entry that opens a page | a name, with no করুন | রুম এডিট, নতুন রুম |
| Something worked | the thing + হয়েছে। | রুম সেভ হয়েছে। |
| Something failed | what did not happen, then what to do | আপলোড হয়নি। আবার চেষ্টা করুন। |
| Before something serious | name the thing and ask | রুমটি ডিলিট করবেন? |
| Its two buttons, when it asks about cancelling or deleting | the same verb, and থাক to back out | ডিলিট করুন, থাক |
| Its two buttons, for anything else | the same verb, and ক্যানসেল to back out | সেশন ক্লোজ করুন, ক্যানসেল |
| A list never filled | এখনও কোনো … নেই, then what to do | এখনও কোনো রুম নেই |
| A search with no result | কোনো … মেলেনি। | কোনো রুম মেলেনি। |
| A field left empty | … দিতেই হবে। | ফোন নম্বর দিতেই হবে। |

- When you do not know what the reader should do next, stop after the first part. Do not make up a step.
- Leave out সফলভাবে ("successfully"), আপনি কি নিশ্চিত? ("are you sure?"), করতে চান? ("do you want to?") and দুঃখিত ("sorry").
- Use হয়েছে, not করা হয়েছে, and হয়নি, not করা যায়নি.
- পাওয়া যায়নি sounds like a failed search. A list never filled is এখনও কোনো … নেই.
- Write আপনি or আপনার only where the reader could mistake whose it is: আপনার দেনা. Never তুমি.
- A person you write about is তিনি, তাঁর, তাঁকে, যাঁর, যাঁকে, always with the chandrabindu, never তার or যাকে.
- Titles and menus use the plain word for many: যাত্রী, সব রুম. গুলো is for particular ones in a sentence. No -সমূহ or -গণ.
- "And" is ও between two words (হজ ও উমরাহ) and আর between two parts of a sentence. এবং is for formal print only.

## Punctuation, numbers and placeholders

- Never use the long dash (—). Use a comma, a colon or a new sentence.
- A message that says what happened, or what to do, ends with ।, however short: ব্যাকআপ হয়েছে।
- Buttons, labels, titles, badges, figures and the headline of a list never filled have no ।.
- On screen, put a button or status name in curly quotes: “সেভ করুন” বাটনে ক্লিক করুন। In help articles make it bold, with no quotes.
- Join টি to its number and leave a space before জন: ৩টি সিট, ৩ জন যাত্রী. Not ৩ টি or ৩টা.
- Taka is written ৫,০০০ টাকা, with lakh commas (১,২৫,০০০ টাকা). Not ৳, BDT or Tk.
- Follow the project's rule on digits. If it has none, use Bengali digits for anything counted, measured or dated, and
  English digits for anything that identifies: phone, passport, cheque and invoice numbers.
- Keep a placeholder exactly as it is, whatever its style (`:name`, `{name}`, `%s`), and join an ending to a name or a
  code with a hyphen: `:name-এর বুকিং`, `:name-কে`,
  `:countটি সিট`, `:count জন যাত্রী`. If the placeholder already prints the currency, do not add টাকা.

## Spelling

| Write | Not |
| --- | --- |
| এখনও, আরও, কখনও | এখনো, আরো, কখনো |
| সাথে, একসাথে | সঙ্গে, একসঙ্গে |
| উপরে | ওপরে |
| আগেই ("already") | আগে থেকেই, ইতিমধ্যে |
| রং, but রঙের and রঙিন | রঙ alone, কালার |
| ফ্রি | বিনামূল্যে |
| হজ, উমরাহ | হজ্জ, হজ্ব, ওমরাহ, ওমরা |

## Words that turn the meaning round

| Take care with | Because |
| --- | --- |
| বাকি, দেনা, পাওনা | Money a client still owes is বাকি. Money you owe is আপনার দেনা. Leave out পাওনা: it can be read either way round. |
| ক্যানসেল, বাতিল, থাক | ক্যানসেল closes a form. বাতিল করুন cancels a real booking or bill. When the question is about cancelling or deleting, the way out is থাক. |
| অ্যাকাউন্ট, হিসাব | An account you open or pick is অ্যাকাউন্ট. হিসাব is the reckoning, the books. |
| হিসেবে, হিসাবে | "As" is হিসেবে. হিসাবে means "into the accounts". |
| কনফার্ম, নিশ্চিত | A booking is কনফার্ম. A person confirming a choice or a password is নিশ্চিত করুন. |
| ভেরিফাই, যাচাই | An email, code or account is ভেরিফাই করুন. A person looking something over is যাচাই করুন. |

## Example

> To record a payment, choose the client's account and press Save. If the amount is more than what is owed, the rest
> stays as an advance.

Translated: পেমেন্ট সংরক্ষণ করতে গ্রাহকের হিসাব নির্বাচন করুন এবং "সংরক্ষণ" বোতাম চাপুন। পরিমাণটি বকেয়ার চেয়ে বেশি হলে
অবশিষ্ট অর্থ অগ্রিম হিসাবে থেকে যাবে।

Written: পেমেন্ট নিতে ক্লায়েন্টের অ্যাকাউন্ট সিলেক্ট করে **সেভ করুন** বাটনে ক্লিক করুন। টাকাটা বাকির চেয়ে বেশি হলে বাড়তিটুকু অগ্রিম জমা থাকবে।

## Before you finish

- Is any word in a **Not** column still there with the meaning its row gives? The same word can be right for another
  meaning: বাকি is wrong for what you owe, and right for what a client owes.
- Does each thing keep one name all the way through?
- Is it clear who owes whom, and what each button will do?
- Any long dash, straight quotes, সফলভাবে, করা হয়েছে or করা যায়নি left, or এবং outside formal print?
- Would you say it aloud like this?
