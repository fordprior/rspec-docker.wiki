Welcome to the rspec-docker wiki!

Some things we might want to rework:
Change base image from alpine to ubuntu 16 or whatever the dev team is using for THEIR containers.
Get the rspec running on _that_, then see if we can add it to their image in ECR
That'll make it so we can just leverage all the AWS access they already have configured
Maybe I can fork off of one of their projects (a stable version), then build it against a new Docker container I create.