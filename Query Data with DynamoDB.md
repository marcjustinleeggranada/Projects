<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Query Data with DynamoDB

**Project Link:** [View Project](http://nextwork.ai/projects/aws-databases-query)

**Author:** Granada Marc Justin Lee  
**Email:** granadamarc96@gmail.com

---

I had tables in DynamoDB on AWS (Amazon Web Services) from the last project. This time I queried them, from the console and from the terminal, and ran one transaction across two tables. It took about an hour, mostly in the terminal.

The transaction surprised me. I assumed updating two tables together would need backend code. It was one command.

## Querying by key

Every table has a partition key, which tells DynamoDB where an item is stored. Some also have a sort key, which keeps items with the same partition key in order.

In the `Comment` table, `Id` is the partition key and `CommentDateTime` is the sort key. So I could ask for one post's comments, but only those after 2024-09-01.

![Query on the Comment table by Id, with CommentDateTime greater than 2024-09-01](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-databases-query_d105b0b0)

## The query I couldn't run

Then I tried to get every comment by User Abdulrahman. DynamoDB wouldn't do it: "The partition key filter cannot be empty."

![Error: The partition key filter cannot be empty](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-databases-query_cb3e260c)

The author isn't part of the key, so a query can't look it up. The only way is to scan the whole table, which gets expensive. You have to know what you'll be asking before you design the table.

## From the terminal

In CloudShell, I fetched one item with the AWS CLI (Command Line Interface):

```bash
aws dynamodb get-item \
  --table-name ContentCatalog \
  --key '{"Id":{"N":"202"}}' \
  --projection-expression "Title, ContentType, Services" \
  --return-consumed-capacity TOTAL
```

It returned a video called "Don't miss out!" and used 0.5 capacity units. I asked for `Services` too, but this item doesn't have it, so DynamoDB just left it out.

![get-item result for item 202, using 0.5 capacity units](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-databases-query_733d9399)

Adding `--consistent-read` guarantees the latest data, but it uses more capacity than the default.

## One transaction, two tables

A new comment has to do two things: get saved in `Comment`, and bump the count in `Forum`. If only one of them happens, the count is wrong.

`aws dynamodb transact-write-items` runs both or neither. Mine added a comment from User Connor and increased the `Comments` count on the "Events" forum by 1.

![transact-write-items command with a Put on Comment and an Update on Forum](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-databases-query_2f65f83e)

---

*Project from [NextWork](http://nextwork.ai/projects/aws-databases-query)*
