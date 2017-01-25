We have a Jenkins test server set up for testing and validating our code.  The idea is that Jenkins can pull our code from GitHub, run tests on it, and report the results back to GitHub.  You can also view detailed results at the Jenkins server's web interface.  You can set up tests to run periodically, or in response to each GitHub push.

Setting up the Jenkins server is described at [[Installing Jenkins]].  It should be up and running at this address: [50.112.42.141](http://50.112.42.141/).

This page is about how to add a new project to the Jenkins server, so that the new project can be automatically tested.

# Accounts

##Jenkins
To get started, you'll need an account on our Jenkins server.  You will probably have to ask David, Nicolas, or Ben Heasly for this.

## GitHub
You also need to make sure that Jenkins can access your repository at GitHub.  The easiest way to do this is to make sure that the GitHub user named `render-toolbox` is an Owner in your GitHub organization.  `render-toolbox`  is a "robot" user that we use just for this purpose, so we have already set up the GitHub-Jenkins communication for it.

We could set up other users, too, but it would take a bit of fussing with the configuration.  See [[GitHub Integration | https://github.com/BrainardLab/MatlabJobSupport/wiki/Installing-Jenkins#github-integration]]

# 