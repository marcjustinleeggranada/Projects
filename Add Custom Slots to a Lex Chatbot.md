<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Add Custom Slots to a Lex Chatbot

**Project Link:** [View Project](http://nextwork.ai/projects/aws-ai-lex2)

**Author:** Granada Marc Justin Lee  
**Email:** granadamarc96@gmail.com

---

BankerBot could say hello, but it couldn't do any banking. I added a `CheckBalance` intent that asks which account you mean and when you were born. It took about 60 minutes.

## Slots

A slot is a blank the bot has to fill before it can help you. `CheckBalance` has two:

- `accountType`, a type I made myself
- `dateOfBirth`, which uses Lex's built-in date type

![The accountType and dateOfBirth slots on the CheckBalance intent](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-ai-lex2_c4fc89af)

For `accountType` I listed the accounts the bank has, plus other words people use for them, like "visa" and "amex" for a credit card. I restricted it to that list, so Lex can't guess an account that doesn't exist.

![Values for the accountType slot, with credit card synonyms](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-ai-lex2_97dc2351)

## Skipping the question

You can put a slot inside a sample sentence:

```
What is the balance in my {accountType} account?
```

I didn't expect this to work so well. If you say "check my savings", Lex picks out "savings" and never asks which account. It only asks for what's missing.

![Test chat for CheckBalance, with the filled slots in the Inspect panel](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-ai-lex2_505be5b8)

There's no balance yet. It only says "Intent CheckBalance is fulfilled". That's the next project.

## Bad dates

If the bot can't read the birthday, it now says so and shows an example of a date that works. I also added a second way of asking the question, so it doesn't repeat itself.

![Failure response for dateOfBirth asking the user to re-enter the date](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-ai-lex2_a028bc8d2)

---

*Project from [NextWork](http://nextwork.ai/projects/aws-ai-lex2)*
