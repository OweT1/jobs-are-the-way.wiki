Page outlining the workflows of this project.

# Workflow v1
## Implementation
Use `python-job-spy` to send job messages based on the search terms provided.
For each search term, eg 'AI Engineer', the jobs found in the search will be broadcasted and sent to the respective channels.
We will then run an hourly CRON job using Github Actions to run the script and trigger the searches and sending to telegram subsequently.

## Problems
Main problem with this implementation is that often the jobs found may be irrelevant to the job search term.
This may be due to the different platforms being used in our job search, which have different results.

## Solution
We could disable some of the platforms and stick to just LinkedIn. However, this could potentially limit the jobs that we are able to find.
Hence, a solution could be to judge the category of the job based on the job role and/or description using a LLM.

# Workflow v2
## Implementation
Based on the problems of the Workflow v1, we will go with a LLM solution - We will do a broad search based on the jobs we want to look for, de-duplicate and thereafter use a LLM to classify the job based on the job title and job description (if found). This would solve the problems from v1 and potentially find more jobs that we want. In general, we are okay with irrelevant job titles being found, since the LLM can filter them out and we do not want to lose any potential job openings that could be relevant; ie we are okay with a low Precision (meaning there can be a high number of False Positives) as long as our Recall is high (meaning we get as many of the relevant job openings as possible).

As with Workflow v1, we still run the hourly CRON job to get the job opening.

## Problems
One Problem we face (same as the Workflow v1) is the inconsistency in the CRON job running. Github Actions CRON jobs are run inconsistently, meaning that even though we set the CRON job to run on an hourly basis at the 0th minute, Github Actions may not necessarily run it at the 0th minute hourly, and can be rather inconsistent.

This leads to 2 scenarios which are problematic:
1. Loss of job postings - Eg CRON job 1 runs at 13:10 (covering jobs from 12:10 to 13:10), and CRON job 2 runs at 14:50 (covering jobs from 13:50 to 14:50), which leads to a loss of jobs openings from 13:10 to 13:50.
2. Duplicated job postings - Eg CRON job 1 runs at 13:50 (covering jobs from 12:50 to 13:50), and CRON job 2 runs at 14:10 (covering jobs from 13:10 to 14:10), which leads to duplicated job postings (which were posted from 13:10 to 13:50).

Another problem we face in production is that due to the Jobspy's implementation, posts that are reposted on LinkedIn will also come up as a job result. While this is a good feature, some companies may repost the same job posting a few times in a short time frame, which will again lead to duplicated job postings to the Telegram channel.

Loss of job postings are bad since we lose out on potential job opportunities, and duplicated job postings are bad since it will clog up the Telegram Channel, though not as bad as the loss of job postings.

## Solution
The main solution to the above would be to introduce some form of state to our CRON job. Since our CRON jobs currently are stateless and are unable to communicate any form of data to the future CRON jobs, we can potentially solve the above problems by implementation some form of Database, mainly a RDMS like Postgres, so that we are able to store the job postings that we have processed previously to prevent duplicated processing. 

This will directly solve our problem of Duplicated job postings.
To solve the loss of job postings, we will simply increase the `HOURS_OLD` to 2 from 1 while maintaining the hourly CRON job, so that even in the worse case scenario where CRON job 1 runs at 13:01 and CRON job 2 runs at 14:59, we are still able to capture all the job postings on an hourly basis, while using the database to prevent duplicated processing.

# Workflow v3 (Current)
## Implementation
Based on the problems of the Workflow v2, we will implement a Postgres service that stores the relevant details of the job posting that we have sent out already, and use it to compare against future job postings to prevent duplicated postings on our telegram channel.

Currently, we will set our schedule to run every 15 minutes (previously 2 hours), and set stricter de-duplication rules and de-duplicate at the following points of time:
- Before iterating through the companies
- Before iterating through the role(s) for each company
- Before sending the Telegram message.

Additionally, to counter the unreliability of Github Action's scheduler, we will use an external scheduler to trigger the workflow rather than using the internal one (which is extremely unreliable). For this, we are currently making use of `cron-job.org` to make the POST requests to Github's API to trigger the workflow.

While the above set-up is not the cleanest and ideal, it is good enough for now, given that as long as the scheduler is consistently triggering the workflow at regular intervals, there should not be any overlapping workflows, assuming that the job postings are relatively spread out.