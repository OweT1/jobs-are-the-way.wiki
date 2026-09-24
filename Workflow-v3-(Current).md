# Implementation
Based on the problems of the Workflow v2, we will implement a Postgres service that stores the relevant details of the job posting that we have sent out already, and use it to compare against future job postings to prevent duplicated postings on our telegram channel.

Currently, we will set our schedule to run every 15 minutes (previously 2 hours), and set stricter de-duplication rules and de-duplicate at the following points of time:
- Before iterating through the companies
- Before iterating through the role(s) for each company
- Before sending the Telegram message.

Additionally, to counter the unreliability of Github Action's scheduler, we will use an external scheduler to trigger the workflow rather than using the internal one (which is extremely unreliable). For this, we are currently making use of `cron-job.org` to make the POST requests to Github's API to trigger the workflow.

For running of backlog runs, we can do so by triggering the Github Actions, and the use of environmental variables. There are 2 being used to control the number of hours to be run - `HOURS_OLD` and `ENABLE_HOURS_OLD`. `HOURS_OLD` is the number of hours that the workflow will run, and `ENABLE_HOURS_OLD` is a boolean flag (in the form of 0 or 1) that determines whether to use the `HOURS_OLD` environmental variable, else it will take from the last workflow's run datetime.

While the above set-up is not the cleanest and ideal, it is good enough for now, given that as long as the scheduler is consistently triggering the workflow at regular intervals, there should not be any overlapping workflows, assuming that the job postings are relatively spread out.