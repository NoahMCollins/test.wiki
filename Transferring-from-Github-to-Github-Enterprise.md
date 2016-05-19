## Transfer
1. Disable Github repository
1. Create a blank repository on Github Enterprise with the same name as the original one from Github
1. Create a default wiki page
1. Ensure that the key for the Github Enterprise and Github account are your workstation. You can test this using the following commands:
 ``` ssh -T git@github.com ``` and ``` ssh -T git@github.azc.ext.hp.com ```
1. Run the transfer script with the name of the repository to be transferred: ``` ./transfer.sh sample-repo ```
1. Change ubuntu-bootstrap to point to new repository
1. Change all referencing Gemfiles to point to the right repository
1. Message all devs to run solist