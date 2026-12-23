# bangla-writing

An agent skill for writing Bengali the way people in a Bangladeshi office say it: app screens, error messages, help
articles, invoices, receipts, accounting, and Hajj, Umrah and travel text.

Translated software often uses Bengali that nobody says aloud. This skill has one test for every word: would the person
at the next desk say it?

| English | Usual translation | With this skill |
| --- | --- | --- |
| Bill saved. | বিল সংরক্ষণ করা হয়েছে। | বিল সেভ হয়েছে। |
| Could not save. Try again. | সংরক্ষণ করা যায়নি। আবার চেষ্টা করুন। | সেভ হয়নি। আবার চেষ্টা করুন। |
| Phone number (optional) | ফোন নম্বর (ঐচ্ছিক) | ফোন নম্বর (না দিলেও চলবে) |
| Waiting for approval | অনুমোদনের অপেক্ষায় | অ্যাপ্রুভ বাকি |
| Opening balance | প্রারম্ভিক জের | ওপেনিং ব্যালেন্স |
| Change role | ভূমিকা পরিবর্তন করুন | রোল বদলান |

## Install

```bash
npx skills add devtarekmia/bangla-writing
```

Then ask your agent to write, translate or review Bengali text. It picks up the skill by itself, or you can name it:

> Use the bangla-writing skill to review the Bengali in this file.

## What is inside

- [`SKILL.md`](skills/bangla-writing/SKILL.md): how to choose a word, patterns for buttons, messages and questions,
  punctuation, numbers, spelling, and the words that can turn a meaning round (বাকি and দেনা, ক্যানসেল and বাতিল).
- Word lists, which the agent opens when the subject needs them:

| List | Covers |
| --- | --- |
| [Screens](skills/bangla-writing/words/screens.md) | buttons, forms, lists, pages, statuses, approvals |
| [People and access](skills/bangla-writing/words/people-and-access.md) | users, login, roles, permissions |
| [Money](skills/bangla-writing/words/money.md) | payments, prices, sales, cash, balances |
| [Books](skills/bangla-writing/words/books.md) | ledger, bills, statements, profit |
| [Hajj and Umrah](skills/bangla-writing/words/hajj-umrah.md) | trips, bookings, seats, rooms, meals |
| [Documents and print](skills/bangla-writing/words/documents-and-print.md) | documents, printing, receipts |

## Good to know

- It is written for Bangladesh, not West Bengal.
- The words are choices, not laws. Where people say both, the skill picks one, so the same thing keeps one name
  everywhere.
- Your own instructions and your project's glossary win over the skill.

Is a word wrong, or missing? Open an issue with the English word, the Bengali you hear people say, and where they say it.

## License

[MIT](LICENSE)
