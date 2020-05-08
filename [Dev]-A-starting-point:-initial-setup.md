## Prerequisites
For a Mac OS X computer, you'll need to install some additional software in order to get a development instance up and running on your local computer.

- First, install `homebrew` if you don't already have it - get it from [https://brew.sh/](https://brew.sh/).
- Install ruby via homebrew with the command `brew install ruby`. While Mac OS X ships with ruby, it is an older version that can't be properly updated; you'll especially run into problems with `bundler`. Make sure to update your `$PATH` to use this version of ruby.
- Install Docker Desktop, available from [https://www.docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop).

### Configuring your AWS CLI

- See instructions [on the CZI Wiki](https://wiki.czi.team/display/SI/AWS+at+CZI)
- Test by running a command such as `aws s3 ls`.

### Configuring Bless
- See instructions [on the CZI Wiki](https://wiki.czi.team/display/SI/blessclient)
- When generating an ssh key, don't enter a passphrase when prompted - blessclient cannot currently read encrypted ssh keys.

### Configuring environment variables
Once you set up the above, you'll have to set a couple environmental variables to begin development. Add the following to your shell's rc file (`~/.zshrc` for ZSH, `~/.bashrc` for Bash), setting the variables to the values in your AWS config:
```
export AWS_ACCOUNT_ID=insertaccountid
export AWS_REGION="aws-region-in-quotes"
export DEPLOYMENT_ENVIRONMENT="dev"
```
Make sure you either `source` the file after doing this or open up a new shell before continuing to make sure the variables are set.

## Setup

To get a local `development` instance running on a Mac OS X computer:

1. Clone this repo.  
**Note**: If you are using SSH keys with Github, you will need to take the extra step of [authorizing them](https://wiki.czi.team/x/GIOB) to work with CZI's single sign-on.`

1. Within the repo run `bin/setup-macos` if you're using macOS and `bin/setup-ubuntu` if you're using Ubuntu:  
* **Note (10/10/2018)**: Prior to running the above command, you may need to configure your AWS CLI. (See Below)
* **Note (06/28/2019)**: Prior to running the above command, you may need to configure Docker to use at least 4 GB of memory and 2 GB of swap.

1. Then run `npm start` in a separate shell and keep it running so frontend changes you make are picked up continuously.

1. Then open `http://localhost:3000` in your browser.

Everything you need to get started should be in `./bin/setup-macos` (or `.bin/setup-ubuntu`). If there's anything missing, please edit and submit a pull request.

To be able to login to the local, staging, and production versions of IDseq, request Auth0 IDseq admin accounts for dev, staging, and production. (David/Jonathan)

## Populating the database
### Caveats
Note: that this requires the proper ssh config to access the deployed versions of the site. Set up [blessclient](https://github.com/chanzuckerberg/blessclient) with the `blessconfig.yml` in idseq-infra.   For CZI deployment, instructions are here:  https://wiki.czi.team/display/SI/Accessing+AWS+Resources+through+BLESS

Note: `bin/clam` requires gems, so to run it locally, run this first: `bundle install`.

Note: If you run into the error `You must use Bundler 2 or greater with this lockfile. (Bundler::LockfileError)`, you can update with the [following steps](https://github.com/jekyll/jekyll/issues/7463#issuecomment-451686361). Also be sure that the right version of ruby is in your `$PATH`; if you installed ruby via homebrew, you can append the following lines to your `~/.zshrc` or `~/.bash_profile` to use it:
```
export PATH="/usr/local/lib/ruby/gems/2.6.0/bin:$PATH"
export PATH="/usr/local/Cellar/ruby/2.6.5/bin:$PATH"
export PATH="/usr/local/opt/ruby/bin:$PATH"
```
### Steps
1. Backup your local `development` DB into a local file:
`docker-compose exec web mysqldump -h db -u root idseq_development | gzip -c > idseq_development.sql.gz`
1. Backup cloud `sandbox` DB into a local file:
`bin/clam sandbox 'mysqldump -h $RDS_ADDRESS -u $DB_USERNAME --password=$DB_PASSWORD idseq_sandbox | gzip -c' > idseq_sandbox.sql.gz`. Note: the env variables will be filled in by the staging server.
1. Overwrite your local `development` DB with data from given backup file (takes ~10min):
`docker-compose run web "gzip -dc idseq_sandbox.sql.gz | mysql -h db -u root --database idseq_development"`
1. Let Rails know it's okay to use data from the sandbox in the local development environment.
`docker-compose run web bin/rails db:environment:set RAILS_ENV=development`
1. If you run into Elasticsearch errors, you need to run the Elasticsearch index script from within the `web` container. Run `docker-compose exec web bash` to open a shell in the `web` container. Go to `/app/lib/tasks` and run `rake create_elasticsearch_indices`. Alternatively, copy and paste the model commands like `User.__elasticsearch__.create_index!(force: true)` and `User.__elasticsearch__.import`. You'll need to repeat this when you dump from sandbox.