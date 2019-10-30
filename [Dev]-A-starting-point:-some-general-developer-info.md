## Setup

To get a local `development` instance running on a Mac OS X computer:

1. Clone this repo.  
**Note**: If you are using SSH keys with Github, you will need to take the extra step of [authorizing them](https://wiki.czi.team/x/GIOB) to work with CZI's single sign-on.`

1. Within the repo run `bin/setup-macos` if you're using macOS and `bin/setup-ubuntu` if you're using Ubuntu:  
* **Note (10/10/2018)**: Prior to running the above command, you may need to configure your AWS CLI. (See Below)
* **Note (06/28/2019)**: Prior to running the above command, you may need to configure Docker to use at least 4 GB of memory and 2 GB of swap.

1. Then run `npm start` in a separate shell and keep it running so frontend changes you make are picked up continuously.

1. Then open `http://localhost:3000` in your browser.

Everything you need to get started should be in `./bin/setup`.   If there's anything missing, please edit and submit a pull request.

## Configuring your AWS CLI

- See instructions [on the CZI Wiki](https://wiki.czi.team/display/SI/AWS+at+CZI)
- Test by running a command such as `aws s3 ls`.

## Configuring Bless
- See instructions [on the CZI Wiki](https://wiki.czi.team/display/SI/blessclient)

## Code structure overview docs

- https://czi.quip.com/bLAGAPbIG7lg/2019-05-31-idseq-web-code-structure-review
- https://czi.quip.com/IT6vAmi1rBQW/2-26-19-Architecture-review
- https://czi.quip.com/5zUbAjyS8TaY/2019-03-07-IdSeq-Code

## Additional engineering references

- https://czi.quip.com/folder/engineering-references
- In particular, new engineers must review "Security Best Practices".

## Managing your local server

Start your server with:
```
# Start the server
docker-compose up -d

# Compile and watch the front-end 
yarn start
```

Note that the `web` Docker container pulls in the latest front-end and back-end code automatically.

If there is a `package.json` update, you will need to re-run `yarn start`.

If there is a `Gemfile` update, you may need to restart the web back-end with `docker-compose restart web`.

## User account logins

You can create an admin user for yourself on your local development instance by doing:

```
docker-compose run web "rails c"

User.create(email: 'your@email.com', name: 'Your Name', password: 'yourpass', password_confirmation: 'yourpass', role: 1)
```

You can then log in with the email/password you specified.

## Render a react component
Since rails is serving the bundled js file, you have access to the global `window.react_component` function provided.
Here's an example to render a react component from rails views.

```
<div id="demo_component">
  <%= javascript_tag do %>
    react_component('Demo', {
      pageSize: '<%=@page_size%>',
      pageDescription: '<%= @page_description %>',
      items: JSON.parse('<%= raw escape_json(@items)%>')
    }, 'demo_component');
  <% end %>
</div>
```

Calling the react_component method autoloads the component called `Demo` from the components directory, second parameters is the props you want passed to that component.
And last but not least, the `div` with id `demo_component` was passed as a third parameter, to tell the function where to render the said component. In our case the current div.


## Testing

For setting up the test database:
```
docker-compose run --rm web "RAILS_ENV=test rake db:drop db:create db:migrate db:seed"
```

For running the tests:
```
docker-compose run --rm web "rake test"
```

## Using GIT and GITHUB for development

```
feature_development_loop:

    # Create a new uniquely named private development branch

    git fetch
    git checkout master
    git checkout -b <user>/<new_unique_branch_name> origin/master

    # ... Do your work here. ...
    # ... git add / rm any files, etc ...

    git commit

    # bin/pr rebases on origin/master, runs tests, pushes to github,
    # and opens your browser on a compare page.  From there you can click
    # to create a new pull request, or click to view the existing pr.

    bin/pr

    # You can repeat bin/pr as often as you want while you work on your
    # feature, as you address review comments, etc.

    # After the pull request is approved and merged into master via github,
    # delete its branch from github, and...

    go to feature_development_loop
```

As part of running tests you may be prompted to run
`bundle install`.   Remember to run that inside the web
docker container, like so: `docker-compose exec web bundle install`.

Your branch is pushed with `--force` to github.  That's fine for your own
private branch.   There should be no shared development branches other than
master (or else the process needs to be updated to treat those the same way
as master is treated).

Add `czi-idseq-eng` as a PR reviewer to request [all members](https://github.com/orgs/chanzuckerberg/teams/czi-idseq-eng) of the team. 


## Environments

In addition to using your local `development` instance, you may obtain access to some shared cloud environments, as follows.

1. Obtain the appropriate PEM key and save it as `idseq_<env>_key.pem`.
1. `chmod 600 idseq_<env>_key.pem`
1. `ssh-add idseq_<env>_key.pem`

You can now run a non-interactive command on a cloud web container like so
`bin/clam <env> 'echo $HOSTNAME'`


## Interactive shells

1. `docker-compose exec web bash` for a shell in your local `development` env.
1. `bin/shell staging bash` for a shell in the cloud `staging` env.

Useful commands inside an interactive shell:

1. `rails console` for ruby interpreter.
1. `rails db -p` for mysql client console.  The `-p` is important in cloud environments.

Sometimes you may be prompted to run a migration or configuration command like `bin/rails db:migrate RAILS_ENV=development`. Make sure to run that inside an interactive shell for the appropriate environment.

### Debugging Permission Denied when running `bin/shell staging`

1. If you just restarted your computer, you may need to re-run:
```
eval "$(ssh-agent -s)"
ssh-add  ~/.ssh/id_rsa
ssh-agent idseq-staging.pem
```

2. Make sure your `.aws/config` file has the correct `role_arn` and `source_profile` in the `[default]` profile. The corresponding `source_profile` in your `.aws/configure` file should contain your AWS access id and access token.

3. Lastly, it's possible that you may be using a particular version of OpenSSH `OpenSSH_7.8p1`, which is blocked. You may need to [upgrade it](https://timhilliard.com/blog/upgrading-openssh-client-mac-osx-using-homebrew/).

## DB backup/restore within and across environments

Note: that this requires the proper ssh config to access the deployed versions of the site. Set up [blessclient](https://github.com/chanzuckerberg/blessclient) with the `blessconfig.yml` in idseq-infra.   For CZI deployment, instructions are here:  https://wiki.czi.team/display/SI/Accessing+AWS+Resources+through+BLESS

Note: `bin/clam` requires gems, so to run it locally, run this first: `bundle install`.

Note: If you run into the error `You must use Bundler 2 or greater with this lockfile. (Bundler::LockfileError)`, you can update with the [following steps](https://github.com/jekyll/jekyll/issues/7463#issuecomment-451686361).

1. Backup your local `development` DB into a local file:
`docker-compose exec web mysqldump -h db -u root idseq_development | gzip -c > idseq_development.sql.gz`
1. Backup cloud `staging` DB into a local file (takes ~5min):
`bin/clam staging 'mysqldump -h $RDS_ADDRESS -u $DB_USERNAME --password=$DB_PASSWORD idseq_staging | gzip -c' > idseq_staging.sql.gz`. Note: the env variables will be filled in by the staging server.
1. Overwrite your local `development` DB with data from given backup file (takes ~30min):
`docker-compose run web "gzip -dc idseq_staging.sql.gz | mysql -h db -u root --database idseq_development"`
1. Let RAILS know it's okay to use staging data locally.
`docker-compose run web bin/rails db:environment:set RAILS_ENV=development`

## Update Lineage Table locally

1. `docker-compose run web "REFERENCE_S3_FOLDER=s3://czbiohub-infectious-disease/references rake update_lineage_db"`
1. `docker-compose run web "rake load_blacklist['config/taxon_blacklist.txt']"`


## Deployment

1. Decide what Docker tag you want to deploy (see https://hub.docker.com/r/chanzuckerberg/idseq-web/tags/). Do not use "branch-master", which is not always what you think it is; choose one that start with "sha-" and make sure the number is the commit you mean to deploy. Travis CI builds a Docker image for every branch continuously at the end of its script.
1. For staging, post in the Slack channel that you are planning on deploying if no objections.
1. Make sure you have checked out `master` branch and it is up to date.
1. Before deploying for the first time, set a SLACK_HOOK env var in your .bashrc or equivalent. `export SLACK_HOOK=https://hooks.slack.com/services/****` (full URL in the password manager).
1. Run `bin/deploy ENV TAG`. Example: `bin/deploy staging sha-b3fbda78`
1. After deploying to staging, the script should post a list of changes in Slack. Otherwise run a command like `git log --pretty=format:\"%h %ad | %s%d [%an]\" --graph --date=short` and post the changes yourself. Ask people to test the changes.
1. When you're ready to deploy to prod, verify that no samples are currently uploading from S3 in IDseq (as a deploy would interrupt them). Post in Slack that you will deploy if no objections. Then run `bin/deploy prod {tag}` and monitor the deploy.
1. When the deploy finishes, verify your changes in prod.

### Deployment Q.A.
a) is it safe to deploy the idseq-web anytime?

> In terms of code, we develop under the assumption that idseq-web master should always be safe to deploy. Before deploying, we broadcast in #proj-idseq slack channel.

b) Do we have anything that needs to be checked first (ex: samples being processed in the pipeline)?

> Yes! Only blocker is that no sample should be uploading when we deploy. That’s the `WAITING` state in the UI (https://idseq.net/home - You can filter `Status` column by `IN PROGRESS` and check if there is something in `WAITING` state). Uploads might would get interrupted during deploy and there is no way to recover the data.

c.1) I noticed it asks to "submit a sample", is there any ""sample" sample" that we should be using for consistency? c.2) I also heard once we cannot have two samples with the same name. Do we need to rename the test sample randomly before uploading it?

> c.1 -> We often use the water sample I shared yesterday as a test. That’s a fairly easy test because it’s a small sample. If it’s an actual pipeline change, you may want to talk to @jsheu who has a more extensive list of test samples of varying sizes, e.g. if you want to test performance.

> c.1 -> The "Submit a sample" part is actually the next section! not the deploy instructions. There is also Boris benchmark sample that automatically runs every push or day at least

> c.2 -> No it will automatically get a _2 or more appended to the end but you might want to provide a dated name

d) What are the steps to check if the submitted sample worked as expected?

> It shows as COMPLETE rather than FAILED, within the typical timeframe expected for a sample of that size (e.g. 1 hour for the water sample).

e) it seems idseq-web project hosts multiple components (pipeline-monitor, result_monitor, web interface, web server). Do all these components get updated at once?
> Yes. You can check the deploy script under idseq-web/bin/deploy

> Yes all the replacements scale up first and then the deployment switches over

f) If I'm setting up a new deployment of idseq-web, what environment configuration should I use?

Deploy in production mode. See the settings in prod.rb. Don't use staging/development/test as those environments may not be suitable for use on the open internet!

## Submit a sample

1. Make sure your AWS CLI is properly configured. i.e. `~/.aws/credentials` and `~/.aws/config` are setup correctly (you may need to follow site-specific instructions for how to do that). Log into your idseq account and follow instructions from this [page](https://idseq.net/cli_user_instructions)
1. `pip install git+https://github.com/chanzuckerberg/idseq-cli.git`
1. `idseq -t idseq1234 -p 'Awesome Project' -s test2 -u localhost:3000 -e fake@example.com --r1 <fastq1.gz> --r2 <fastq2.gz>`


## Dependencies

https://github.com/kislyuk/aegea


## ESLint

You can run ESLint for JSX linting checks. Uses our shared .eslintrc settings.

- Manual: `./node_modules/.bin/eslint app/assets/src --ext .js,.jsx`
- Auto-fix dry run: `./node_modules/.bin/eslint app/assets/src --ext .js,.jsx --fix-dry-run`
- Auto-fix: `./node_modules/.bin/eslint app/assets/src --ext .js,.jsx`

- Prettier is another code formatting tool: https://github.com/prettier/prettier

## Profiler

- Go to: https://github.com/chanzuckerberg/idseq-web/wiki/%5BDev%5D-Profiling-and-performance-optimization

## Index Update

- See  [Index Update Instructions](https://github.com/chanzuckerberg/idseq-web/wiki/IDSeq-Index-Update-Instructions)

## Adding a new ruby gem

Add the line to `Gemfile`, then re-build the docker image with `docker-compose build web`.

## How to update a gem that's only in Gemfile.lock

- Add the version restriction you want to the Gemfile explicitly. Example: `gem "actionview", ">= 5.1.6.2"`
- Run `bundle update actionview` and view conflicts (Example: Consul has a set actionview version).
- Run `bundle update actionview consul` to update multiple gems at once and resolve conflicts (if possible)
- Rebuild the container `docker-compose build web`
- Test that the container works
- Put up a pull request

- Or try using a tool like `bundler-stats` https://olivierlacan.com/posts/why-wont-bundle-update/ https://stackoverflow.com/questions/11159282/why-is-gem-still-outdated-after-bundle-update