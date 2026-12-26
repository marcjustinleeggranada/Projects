<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Set Up Multiple Slots in a Lex Chatbot

**Project Link:** [View Project](http://nextwork.ai/projects/aws-ai-lex5)

**Author:** Granada Marc Justin Lee  
**Email:** granadamarc96@gmail.com

---

Last part of the series. I taught BankerBot to transfer money between accounts, then rebuilt the whole bot from a template. It took about 45 minutes, including one permission error.

## Transfers

`TransferFunds` needs three things: the account the money comes from, the account it goes to, and the amount.

Both accounts use the same `accountType` slot type from before. The choices are the same, so there was no reason to make a second one.

![A transfer of 1000 from Checking to Savings, confirmed by the user](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-ai-lex5_67890123)

Before doing anything, the bot repeats the details and asks if it can go ahead. If you say no, it cancels.

![Confirmation prompt and decline response for TransferFunds](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-ai-lex5_97dc2351)

## The visual builder

Lex can also show an intent as a flowchart, and you can edit it there by dragging cards around.

![TransferFunds shown as a flowchart in the visual builder](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-ai-lex5_12345678)

I used it to add a question after the transfer. If you say yes, the bot takes you to `CheckBalance`.

![New card after the transfer that can lead to CheckBalance](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-ai-lex5_9cac15cd4)

## Rebuilding it from a template

I had been clicking through this bot for five projects. With AWS (Amazon Web Services) CloudFormation, I uploaded one YAML (YAML Ain't Markup Language) file and got all the intents, slots and the Lambda function in a few minutes.

![Five intents created from the template](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-ai-lex5_c4fc89af)

Then I tested `CheckBalance` and got an access denied message. The bot and the function both existed, but the function didn't allow Lex to call it. I added a policy to `BankingBotEnglish` that lets Lex invoke it, and it worked.

![Policy statement allowing Lex to invoke the Lambda function](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-ai-lex5_505be5b8)

---

*Project from [NextWork](http://nextwork.ai/projects/aws-ai-lex5)*
