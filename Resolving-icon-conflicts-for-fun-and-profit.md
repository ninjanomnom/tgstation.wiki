### oranges guide to resolving icon conflicts in git

Assumings the following layout of your git repository

**origin** : points to your own fork of tgstation

**upstream** : points to the tgstation repository itself


    git checkout {yourbranch}
    #Use dreammaker to copy your changed conflicting icon/iconstates out of the project
    #folder to somewhere safe
    #YOU MUST DO THE ABOVE STEP OR YOU WILL LOSE YOUR ICON/ICON STATES
    git fetch upstream
    git merge upstream/master
    #At this point git will stop and complain about conflicts in a binary file (your dmi)
    #first reset the file to match the latest on tgstation's master branch
    git reset --hard upstream/master -- path/to/conflicted/file.dmi
    #copy your changed icon back into the dmi from your safe space using dreammaker
    #save and close DreamMaker
    git add path/to/conflicted/file.dmi
    git commit


### but oranges, I am a brainlet and I use tortise git
Right-click on your repository and use the `start Git Bash Here`

### I use github desktop because I'm even worse than that previous guy
There's no hope for you, install git-bash for windows https://git-scm.com/downloads and right click on your repository and use the `start Git Bash here` option