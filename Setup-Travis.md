#### Verify GitHub is configured correctly.
Make a change.  Edit `README.md` to include your name and team name.

    git add README.md
    git commit -m "Added my name to the README file."
    git push

If you have never run the `git push` on this (virtual) machine to GitHub you will get a prompt to set up your configuration:

    git config --global user.email "you@example.com"
    git config --global user.name "Your Name"
    git config --global push.default matching

Verify that your change to the README shows up on GitHub.com.

#### Travis Account
Go to [Travis CI](https://travis-ci.com/) and sign in with your GitHub.  Only one person on the team needs to do this.  This person must be the owner of the repository.

Follow their prompts to turn on Travis for this repo (short for repository).  

Test that Travis is working as expected.  Make another change and see whether the build passes.  It normally takes about 5 minutes, so go get a cup of coffee from Blue Java.

Additional guidance on setting up Travis CI for Python is available at [Travis CI](https://docs.travis-ci.com/user/languages/python/).
