# Create a Team Token

On Terraform Cloud, click on your organization, then `Settings`, and then on the side menu, click on `API Tokens`:

> Team API tokens are used by services, for example a CI/CD pipeline, to perform plans and applies on a workspace. To generate a team API token, go to the Teams page in your organization settings, select a team, and generate a new token at the bottom of the page.

Save this token carefully. 

After you have downloaded `tecli`, you can configure it to use the token you just generated.

It's recommended that you use `profile` to help you operate only over `workspaces` that belong to that organization.
