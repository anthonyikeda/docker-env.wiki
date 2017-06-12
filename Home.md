Welcome to the docker-env wiki!

So this is my attempt at giving back. I've been using tools from the developer community for a long time and at times moving on because the tool didn't exist. This isn't all that big a deal but it's just there to make life a bit easier - managing a manifest of accessible docker envs from the command line.

I'm not a great Go programmer but since I don't expect a JHVM to be installed on each and every machine it seemed like the best fit for a project such as this.

What is docker-env?
Well quite simply as I mentioned it's just a way to manage an inventory of docker-machines whether they are remote or local.

Some don't realise it but docker has a rich API that allows you to connect to machines not only locally but remotely (AWS, GCloud, Azure, local data center, anywhere that is tcp accessible).

