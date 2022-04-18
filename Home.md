# Overview

This App was created to show metadata of samples from DMP Recapture Repository in various stages of processing. There are 3 user roles:
1. Admin: View everything
2. Clinical: View most relevant columns, including some restricted values, with certain samples (failed, not-processed, etc) filtered out. 
3. Non-clinical: View most relevant columns, excluding some restricted values, with certain samples (failed, not-processed, etc) filtered out. This is the default view. 

There are 3 environments in which to run the tracker:
1. Production: Used by all. Shows saved information in the Prod database.
2. Development: Used for testing. Shows saved information in the Dev database.
3. Local: Also used for testing, but only viewable by the tester. Shows saved information in the Dev database.

The environment can be changed by editing the config file `sample-tracking-api/app/lims_user_config`. 

# Local testing

After cloning your branch to a fresh directory, you will need to perform some setup before running for the first time.

## Setup
Create a virtual miniconda environment and install packages in `sample-tracking-api/requirements.txt`. Python 3.9.7 works as of 4.18.22. This will run the API of the app.

Copy a configuration file from the dev codebase on delphi, for example:
`cp /data/www/flask/sample-tracking-dev/sample-tracking-api/app/lims_user_config /path/to/mydir/sample-tracking-api/app/`
Then edit the file so that `env: dev` becomes `env: local`

## Execution
You will need two sessions:
1) One session where the conda environment is activated and running:
```
cd /path/to/mydir/sample-tracking-api/
python run.py
```
2) One session where the frontend is running:
```
cd /path/to/mydir/sample-tracking-frontend/
npm run start-local
```
If you get an error related to `react-scripts`, you may need to install the package using: `npm i react-scripts`

Either of the two sessions must be opened using ssh tunneling. For example:
```
ssh -L 8080:localhost:3000 -L 5000:127.0.0.1:5000 delphi.mskcc.org
```
And then you will be able to access from http://localhost:8080 . The other port, 5000, is necessary if you want to test API calls from your local environment. With the example above, you would use the api endpoint "http://localhost:5000"

## Testing different roles

User roles are generally managed using EZGroups. A quicker way to test roles, especially for local testing, is to change `ADMIN_GROUPS` or `CLINICAL_GROUPS` in `sample-tracking-api/app/__init__.py`. For example, a tester who has the default "non-clinical" role but has membership in the LDAP group "zzPDL_Group2", can switch to admin view with the following line-change:
```
#previous
ADMIN_GROUPS = ['zzPDL_Group1']
#testing
ADMIN_GROUPS = ['zzPDL_Group1','zzPDL_Group2']
```

# Making changes to the database

Flask gives you the ability to manage the structure of the database in a versioned manner. If you need to add or remove columns from the database, you should do so through flask. You can do so in the conda environment with these commands as a rough guide:
```
cd /path/to/mydir/sample-tracking-api/
python manager.py db migrate
# a successful migrate command creates an executable script that should first be revised
python manager.py db edit 
python manager.py db upgrade
```
Sometimes you may not be able to migrate automatically until you reconcile the versioning held in `sample-tracking-api/migrations/versions/`. Run `python manager.py db` to see all available commands.

When migrating the database, make sure to edit the `env` parameter in `lims_user_config` to set the correct database URI. 