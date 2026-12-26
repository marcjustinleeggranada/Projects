<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Save User Info with a Lex Chatbot

**Project Link:** [View Project](http://nextwork.ai/projects/aws-ai-lex4)

**Author:** Granada Marc Justin Lee  
**Email:** granadamarc96@gmail.com

---

BankerBot asked for your birthday every time you checked an account, even twice in a row. I made it remember. It took about 60 minutes, with no extra code.

## Context tags

Lex can pass information from one intent to another with a context tag. One intent sets it, and another checks for it.

I added an output tag called `contextCheckBalance` to `CheckBalance`. It holds on to the birthday once you've given it.

![Creating the contextCheckBalance tag, expiring after 5 turns or 90 seconds](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-ai-lex4_97dc2351)

## The follow-up

Then I made a second intent, `FollowupCheckBalance`, for questions like "What about checking?".

![Sample phrases for FollowupCheckBalance](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-ai-lex4_12345678)

It uses `contextCheckBalance` as its input, so it only works after a normal balance check. Without that, there's no birthday saved and the bot can't answer. I turned on the Lambda hook here too, so it returns a balance.

![Lambda code hook turned on for the follow-up intent](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-ai-lex4_c4fc89af)

## Testing it

I checked my credit account and gave my birthday. Then I typed "and savings?" and got the savings balance right away, with no birthday question.

![BankerBot answering "and savings?" without asking for the birthday again](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-ai-lex4_505be5b8)

## How long should it remember?

The default is 5 turns or 90 seconds. I cut it to 1 turn or 5 seconds to see what happens. You have to ask your follow-up right away, or it forgets you.

![Context expiry changed to 1 turn or 5 seconds](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-ai-lex4_81b763822)

Shorter is safer on a shared device. Longer is better if someone has to go find a bank statement.

---

*Project from [NextWork](http://nextwork.ai/projects/aws-ai-lex4)*
