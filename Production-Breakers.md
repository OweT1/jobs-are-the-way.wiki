There are some production breakers with our current solution, primarily due to that our resources are free and limited. There are currently 2 breakers:

# 1) Database Layer
We are currently using NeonDB's free tier, however this comes with limited storage and compute. Storage space is more than enough, but the limited compute hours will cause our workflow to error out completely once it runs out.

Hence, in the optimal scenario, we will need to continuously monitor our remaining compute hours, and consider doing a migration to a new database table when the compute hours are running out.


# 2) LLM Layer
We are currently using OpenRouter as our LLM provider. We are using their upgraded free tier, which allows us to make up to 1,000 API calls / 24 hours. This will usually not break, though it is a possibility. To counter-act this, we have set up our LLM service in such a way that incorporates multiple API keys, and allows for a more resilient LLM layer.

# Recovery
In the event of such failures, we want to make backfilling as seamless as possible. The current backfilling method is via the use of 2 environmental variables, `HOURS_OLD` and `ENABLE_HOURS_OLD` - This enables us to backfill for however many hours we want, though there can be 'duplicates' if our DB layer is the point of failure.