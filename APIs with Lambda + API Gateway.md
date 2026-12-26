<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# APIs with Lambda + API Gateway

**Project Link:** [View Project](http://nextwork.ai/projects/aws-compute-api)

**Author:** Granada Marc Justin Lee  
**Email:** granadamarc96@gmail.com

---

I built a small API (Application Programming Interface) on AWS (Amazon Web Services) that looks up a user by ID, with no server to manage. API Gateway takes the request and a Lambda function does the work. It took about an hour. Publishing and exporting the documentation was the hardest part.

This is the logic tier of a three-tier app, the part between the website and the database.

## The function

`RetrieveUserData` takes a `userId` from the request, looks it up in a DynamoDB table called `UserData`, and sends back the user. If there's no match, it returns a 404 with "No user data found".

![The RetrieveUserData function code in the Lambda editor](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-compute-api_a1b2c3d5)

## The API

Lambda needs something in front of it that can take web requests. I created a REST (Representational State Transfer) API called `UserRequestAPI` for that.

![UserRequestAPI just created, with no methods yet](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-compute-api_m3n4o5p6)

I added a `/users` resource, which is the path, and a `GET` method on it, which is the action. The method passes each request to my function.

![Creating the GET method and pointing it at the Lambda function](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-compute-api_c9d0e1f2)

## Deploying it

An API has to be deployed to a stage before anyone can call it. I made one called `prod`.

![Deploying the API to a new stage named prod](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-compute-api_3ethryj2)

I opened the invoke URL (Uniform Resource Locator) in my browser and got an error. I had opened the bare address, without the `/users` path or a `userId`, so there was nothing for it to look up.

## Documentation

I wrote documentation for the API in API Gateway, published it to `prod` and exported it as a JSON (JavaScript Object Notation) file in Swagger 2.0 format. It lists the `/users` path, the `GET` method and the Lambda function behind it, so another developer could use the API without asking me.

![Exported Swagger 2.0 file showing the /users path and its GET method](http://nextwork.ai/mischievous_gray_loyal_tuke/uploads/aws-compute-api_z9a0b1c2)

---

*Project from [NextWork](http://nextwork.ai/projects/aws-compute-api)*
