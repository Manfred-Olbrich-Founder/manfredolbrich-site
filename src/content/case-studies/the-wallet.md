---
order: 2
code: "CS-02"
category: "Product design"
status: "Live with families"
visual: "wallet"
title: "The Wallet: subscriptions that survive real family life"
summary: "How I replaced spreadsheets and guesswork with one account that tells a parent what they have paid for, tells a tutor what they are owed, and never gets in the way of a lesson."
card:
  problem: "Parents saw a ledger of payments, not how many lessons they had left. Behind the scenes, matching customer payments to tutor invoices took detective work in spreadsheets."
  action: "Designed a credit account that is created automatically when a parent signs their plan in HubSpot, our CRM, with clear rules for weekly cadence, five-week months and rescheduling."
  result: "Parents see their plan, remaining credits and next charge at a glance. Account managers stopped tracking lesson credits in spreadsheets."
  headline: "Parents see their plan, remaining credits and next charge at a glance. Account managers stopped tracking lesson credits in spreadsheets."
facts:
  - label: "My role"
    value: "Product owner and author of the specification"
  - label: "Worked with"
    value: "An external engineering team, sales and account managers"
  - label: "Connected systems"
    value: "HubSpot CRM, payments, virtual classroom, lesson transcripts"
  - label: "When"
    value: "February to September 2026, two versions"
problem:
  heading: "Nobody could answer a simple question."
  lead: "“How many lessons do I have left?” A parent could not see it, and we could not answer without digging."
  points:
    - title: "Parents saw payments, not lessons"
      text: "Their account showed a ledger of what they had paid. It did not show how many lessons that bought, or how many were left in a package."
    - title: "Reconciliation was detective work"
      text: "Some lessons had taken place off the platform. Matching each customer payment to the right tutor invoice meant piecing the record together by hand."
    - title: "Every account was set up by hand"
      text: "After a sale, someone created the family's account manually. That caused delays, wrong lesson counts and mistakes in tutor pay, and account managers tracked credits in spreadsheets."
steps:
  label: "How it works"
  heading: "One payment sets everything in motion."
  items:
    - title: "A parent pays for a plan"
      text: "The signed deal in HubSpot, our CRM, carries the plan, the learners and the tutor."
    - title: "The account builds itself"
      text: "Credits, permissions and tutor rates are created automatically. Target: within five minutes."
    - title: "A weekly schedule appears"
      text: "Recurring lessons are generated from the plan, on a rolling window of six to eight weeks."
    - title: "A lesson is checked"
      text: "Before any credit is used, three signals must agree: the lesson lasted at least 20 minutes, the assigned tutor was there, and the student spoke."
    - title: "Three records update at once"
      text: "The credit is used, the parent is told, and the lesson lands on the tutor's invoice."
decisions:
  heading: "Three calls I made, and why."
  items:
    - title: "Sell a weekly rhythm, not a pile of credits"
      text: "Families think “maths every Tuesday at five”, not “four credits a month”. So the plan is shown as a weekly rhythm, and the credit maths runs underneath."
    - title: "The schedule leads, the ledger follows"
      text: "Billing is monthly, but some months have five Tuesdays. I ruled that the system may go one lesson into the negative and settle it at the next payment. The parent never sees a warning, and the child never misses a lesson over an accounting quirk."
    - title: "A lesson counts only when three signals agree"
      text: "It lasted at least 20 minutes, the assigned tutor was present, and the student spoke, confirmed from the transcript. If any signal is missing, the lesson is flagged for a person to decide. No credit is taken on a guess."
result:
  heading: "Everyone can now answer the question."
  items:
    - title: "Parents"
      text: "See their plan, what they have paid for, their remaining credits and their next charge, in one place."
    - title: "Account managers"
      text: "Stopped tracking lesson credits in spreadsheets. The system prompts them when a family needs attention."
    - title: "Finance"
      text: "Every customer payment ties to a lesson and every lesson ties to a tutor invoice. No more detective work."
---
