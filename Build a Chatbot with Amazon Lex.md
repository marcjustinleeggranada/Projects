<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Build a Chatbot with Amazon Lex

**Project Link:** [View Project](http://nextwork.ai/projects/aws-ai-lex1)

**Author:** Granada Marc Justin Lee  
**Email:** granadamarc96@gmail.com

---

I built BankerBot, a banking chatbot, with Amazon Lex. This first version only says hello and tells you when it's lost. It took about 60 minutes, and creating the blank bot was around 5 of those.

## The confidence score

I left one setting at its default: a confidence threshold of 0.40. Lex has to be at least 40% sure what you mean before it answers.

![Language settings with the confidence threshold at 0.40](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-ai-lex1_97dc2351)

I also gave the bot a basic IAM (Identity and Access Management) role, since it will need to call Lambda later.

## Saying hello

An intent is something the user wants to do, like check a balance. My first one was `WelcomeIntent`, with a few sample greetings.

"Hi" and "Hello" worked. So did "Help me" and "Hiya". Lex matches things that are close to the samples, so I don't have to list every greeting.

"How are you" and "good morning" didn't. They scored under 40%, and the bot replied "Intent FallbackIntent is fulfilled", which means nothing to a customer.

![BankerBot answering hello but failing on how are you and good morning](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-ai-lex1_505be5b8)

## A better "I don't understand"

`FallbackIntent` is what runs when nothing else matches. I replaced its default message with one that says what the bot can help with, and added a second version so it doesn't repeat itself every time.

![BankerBot using two different fallback messages](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-ai-lex1_c4fc89af)

## Answering faster

I also added initial responses, which are short messages sent as soon as an intent is matched. Now the bot says "One moment..." or "Hmm..." before the full reply. I told it I wanted ballet tickets to test it.

![BankerBot saying One moment and Hmm before its fallback message](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-ai-lex1_09bcb9701)

---

*Project from [NextWork](http://nextwork.ai/projects/aws-ai-lex1)*
