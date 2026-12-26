<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Load Data into DynamoDB

**Project Link:** [View Project](http://nextwork.ai/projects/aws-databases-dynamodb)

**Author:** Granada Marc Justin Lee  
**Email:** granadamarc96@gmail.com

---

I created some DynamoDB tables on AWS (Amazon Web Services), first by clicking through the console and then from the command line, and loaded data into them. It took about an hour.

The command line won. I made four tables from one terminal session instead of filling in the same form four times.

## The first table, by hand

I made `NextWorkStudents` in the console and added one item: Nikko, with 4 projects complete.

DynamoDB calls a record an item and its fields attributes. Unlike a relational database, items in the same table don't need the same attributes.

![NextWorkStudents table with one item: Nikko, ProjectsComplete 4](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-databases-dynamodb_a3cefee0)

## Keeping it free

Capacity is measured in RCUs (Read Capacity Units) and WCUs (Write Capacity Units). The Free Tier covers 25 of each plus 25 GB (gigabytes) of storage.

I set both to 1 and turned auto scaling off. With it on, a burst of traffic could push the table past the free limits and onto my bill.

![Provisioned capacity with auto scaling off, 1 read unit and 1 write unit](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-databases-dynamodb_ef47dd8f)

## Four more, from the terminal

I used CloudShell, a terminal inside the AWS console. It's already logged in and has the AWS CLI (Command Line Interface) installed, so there was nothing to set up. I ran `aws dynamodb create-table` for each of these:

- `ContentCatalog`, keyed by `Id`
- `Forum`, keyed by `Name`
- `Post`, keyed by `ForumName`, sorted by `Subject`
- `Comment`, keyed by `Id`, sorted by `CommentDateTime`

![Four create-table commands in CloudShell, each returning CREATING](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-databases-dynamodb_81e0258b)

Then I loaded each one from a JSON (JavaScript Object Notation) file:

```bash
aws dynamodb batch-write-item --request-items file://ContentCatalog.json
```

`UnprocessedItems` came back empty all four times, so nothing got skipped.

![batch-write-item run for all four tables with no unprocessed items](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-databases-dynamodb_791c600b)

## Looking at the data

`ContentCatalog` has 6 items: three projects and three videos.

![ContentCatalog with six items, a mix of Project and Video](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-databases-dynamodb_b481c730)

I opened a project and found attributes like `Difficulty` and `ProjectCategory`. I added a new one, `StudentsComplete`, to that item only. The videos don't have any of those, and DynamoDB doesn't mind. In a relational database, that would have meant a new column for every row.

![Editing a ContentCatalog project item and its attributes](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-databases-dynamodb_b481c731)

The other benefit is speed. The partition key tells DynamoDB where an item is stored, so it goes straight there instead of scanning the table.

---

*Project from [NextWork](http://nextwork.ai/projects/aws-databases-dynamodb)*
