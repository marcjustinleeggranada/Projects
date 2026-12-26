<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Connect Amazon Lex with Lambda

**Project Link:** [View Project](http://nextwork.ai/projects/aws-ai-lex3)

**Author:** Granada Marc Justin Lee  
**Email:** granadamarc96@gmail.com

---

BankerBot could ask which account you wanted, then had nothing to tell you. I connected it to a Lambda function on AWS (Amazon Web Services) so it answers with a balance. It took about 60 minutes.

The balance is made up. The function picks a random number, since there's no real bank behind this.

## The function

`BankingBotEnglish` is a Python function. It reads the account type Lex collected and returns a message with a random amount.

![The BankingBotEnglish Python code in the Lambda editor](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-ai-lex3_97dc2351)

## Connecting them took two steps

First, I attached the function to `TestBotAlias`, the alias Lex gives you for testing. An alias points to a version of the bot. I set the function to `$LATEST`, so it always runs my newest code.

![TestBotAlias connected to BankingBotEnglish at $LATEST](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-ai-lex3_c4fc89af)

That tells the bot which function it has. It doesn't tell it when to use it. For that I turned on a code hook in the `CheckBalance` intent, so Lambda runs once both slots are filled.

![Fulfillment settings with the Lambda code hook turned on](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-ai-lex3_505be5b9)

## It works

I asked for my balance, said "visa", gave a birthday and got $392.47. It also understood that "visa" meant my Credit account.

![BankerBot returning a Credit balance of $392.47](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-ai-lex3_505be5b8)

## Making it mine

The default reply was boring, so I changed the Python code to pick from a few descriptions. Now it says things like:

> Hello! Your Savings account balance, tucked away in bank of Marc-Lee, is currently $131.05

![Python code that picks a random description for the reply](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-ai-lex3_38b5f5691)

---

*Project from [NextWork](http://nextwork.ai/projects/aws-ai-lex3)*
