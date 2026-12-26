<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Automate Your Calendar with AI

**Project Link:** [View Project](http://nextwork.ai/projects/ai-agent-nocode)

**Author:** Granada Marc Justin Lee  
**Email:** granadamarc96@gmail.com

---

I built a chat assistant that adds events to my Google Calendar. I type something like "book a team standup tomorrow" and it shows up. It took about 1 hour, with no real code. Then I gave it a personality, and it got weird.

I used n8n, a tool for building automations by connecting blocks, with ChatGPT doing the reading.

![The n8n dashboard](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/ai-agent-nocode_c9d8f7a2)

## The trigger

The workflow starts whenever I send a message in n8n's chat window. I tested it with "Hello".

![The chat trigger receiving "Hello"](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/ai-agent-nocode_a4b3c2d1)

## The brain

I connected that to an AI (Artificial Intelligence) Agent block.

![Chat trigger connected to the AI Agent](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/ai-agent-nocode_fmtkjyrg)

It uses OpenAI's `gpt-4o-mini`, with my own API (Application Programming Interface) key. This part slowed me down. I kept looking for a general settings page for the key, but it goes inside the block itself.

![OpenAI Chat Model set to gpt-4o-mini](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/ai-agent-nocode_o5p6q7r8)

## The calendar

Then I gave the agent Google Calendar as a tool. I had to let n8n view, edit and share my events.

![Google Calendar block with the default start and end times](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/ai-agent-nocode_c9d8dfgv2)

By default, every event starts right now and lasts an hour. I changed both times to `$fromAI`, so the agent fills them in from my message.

![Start and end times set with fromAI](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/ai-agent-nocode_897rg465e)

## It doesn't know what day it is

"Tomorrow" means nothing to a model that doesn't know today's date. I put the current date in the system message with a DateTime function. It has to be in Expression mode, or n8n sends the code as plain text.

![System message with the current date added](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/ai-agent-nocode_rfgdhn456)

## Testing it

I asked for a team standup tomorrow and checked my calendar. The event was there, but without a title.

![The untitled event the assistant added to my calendar](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/ai-agent-nocode_w3x4y5z6)

## Giving it a personality

First I told it to be extremely enthusiastic. Every booking became a party, with emojis everywhere.

Then I gave it rules: meetings only at prime-number minutes, only on even dates, and only after asking about my mood. It followed them. It turned down odd dates to protect the "cosmic balance".

![The assistant asking about my mood and suggesting a prime-numbered minute](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/ai-agent-nocode_fewargtr52)

Not useful, but it shows how much the system message controls.

---

*Project from [NextWork](http://nextwork.ai/projects/ai-agent-nocode)*
