# Jorge Grajal

Full stack developer in León, Spain, working with Java, TypeScript and AWS. Most recently I built financial applications for Spanish banks at Xeridia.

**I'm available now** and looking for a full stack or cloud role, ideally one with backend design, cloud architecture and access control.

[Portfolio](https://jorgegrajal.dev) · [LinkedIn](https://linkedin.com/in/jorgegrajal) · [AWS Certified Solutions Architect – Associate](https://www.credly.com/badges/9f72a7e0-75d3-4646-a229-aa10a67bac77/public_url)

## CloudBox

A personal cloud drive on serverless AWS. I designed the architecture, wrote the app and defined all of the infrastructure in Terraform.

<a href="https://github.com/grajal/cloudbox"><img src="https://raw.githubusercontent.com/grajal/cloudbox/main/docs/demo.gif" alt="CloudBox demo: creating folders, then uploading, renaming, downloading and deleting a file" width="720"></a>

- Files go straight from the browser to S3, so Lambda's size limits don't apply.
- Each API route has its own Lambda function and its own IAM role.
- Storage quotas are counted in a DynamoDB transaction, so they hold under concurrent uploads.

[Open the app](https://cloudbox.jorgegrajal.dev) · [Code and design decisions](https://github.com/grajal/cloudbox)

## Other work

**SwimApp** helps swimming coaches see how each swimmer slept, recovered and trained, and ask an AI assistant for training recommendations. I built it with Next.js, NestJS and Prisma during my internship at CDS, a Hewlett Packard Enterprise company.<br>
[Demo](https://swimapp.jorgegrajal.dev/login) · [Frontend](https://github.com/grajal/swim-app-frontend) · [Backend](https://github.com/grajal/swim-app-backend)

**Mubeo** is a student discount card. I built the backend that takes the payment, generates the Apple Wallet or Google Wallet card and emails it to the student. Closed source.

## What I work with

- **Backend:** Java, Spring Boot, Node.js, NestJS, Python
- **Frontend:** TypeScript, React, Next.js, Tailwind CSS
- **Cloud:** AWS, Terraform, Docker, Azure, Microsoft Entra ID
- **Databases:** Oracle SQL, PostgreSQL, DynamoDB
