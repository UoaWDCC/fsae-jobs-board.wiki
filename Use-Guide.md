# Member

## Registration

## Search and Apply Jobs

# Sponsor
## Registration

## Create, Edit, Delete Job Posts
### Job post details

### Job post application form

### Track applicants

# Alumni
## Registration



# Admin
## Job Post Management

## Account Management

## Invite Code System

## Audit Logging

## Default admin account

On server start-up, if there's no existing admin account in the database, the System will create a default one.
You can also use this method to revive access if you accidentally delete the admin repository in the database.

To configure your own default admin account, modify variables DEFAULT_ADMIN_EMAIL and DEFAULT_ADMIN_PASSWORD in your Environment file

# Environment file setup:
Your environment file should be put in the /api folder and should contain the following fields:
- JWT_SECRET
- MONGODB_URI
- RESEND_API_KEY
- AWS_ACCESS_KEY
- AWS_SECRET_ACCESS_KEY
- AWS_REGION
- AWS_BUCKET_NAME
- DEFAULT_ADMIN_EMAIL
- DEFAULT_ADMIN_PASSWORD
