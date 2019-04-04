
## Gitflow Workflow and best practices.
**Branch Naming**
- {story-type}-{2-3 word summary}-{pivotal tracker id}
  e.g. ft-user-signup-18922838

**Commit**
- e.g. git commit -m "feature(signup):create signup page
  -create descriptive signup form
  [Starts #172839922]

**Pull Request**
What does this PR do?
User account signin

Description of Task to be completed?
Have the following endpoint working
POST /api/v1/auth/signin

How should this be manually tested?
After cloning the repo, cd into it and run "npm run dev".

Use Postman to test the endpoint above
NB: Request body are {email and password}

Any background context you want to provided?
NA

What are the relevant pivotal tracker stories?
[#164982322](link)