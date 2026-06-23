# Implementation
Use `python-job-spy` to send job messages based on the search terms provided.
For each search term, eg 'AI Engineer', the jobs found in the search will be broadcasted and sent to the respective channels.
We will then run an hourly CRON job using Github Actions to run the script and trigger the searches and sending to telegram subsequently.

# Problems
Main problem with this implementation is that often the jobs found may be irrelevant to the job search term.
This may be due to the different platforms being used in our job search, which have different results.

# Solution
We could disable some of the platforms and stick to just LinkedIn. However, this could potentially limit the jobs that we are able to find.
Hence, a solution could be to judge the category of the job based on the job role and/or description using a LLM.